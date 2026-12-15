---
name: "gex-valuation-screen"
description: "Screen Geeks of Finance: collect Strongly Positive GEX stocks from the PCS screener (default) or the PMCC Screener (option PMCC), keep those rated Fairly Valued or Undervalued on Stocks > Valuation, drop Value Trap and Overpriced Risk evaluations and flag other negative ones."
---

# GEX + Valuation screen (dashboard.geeksoffinance.com)

Work in the user's own Chrome tab through the Claude in Chrome side-panel tools (mcp__claude-device__chrome_*). The user is already signed in.

## Option: which screener

This skill takes one optional option naming the saved screener to scan:
- **PCS** (default): the saved "PCS screener".
- **PMCC**: the saved "PMCC Screener".

The user may give it as an argument (`/gex-valuation-screen PMCC`), as `gex-valuation-screen:PMCC`, or in words ("run the GEX screen on PMCC"). Match case-insensitively. With no option, use PCS. With any other value, stop and ask which of the two they meant.

In the rest of this skill, **the chosen screener** means the one picked here. Don't change any of its filters. Name the chosen screener in the first message you send and again in the final report.

Do NOT call the site's API directly (fetch to dashboard-api.geeksoffinance.com). That was refused. Read only what the page shows.

## Part 1: The chosen screener, Strongly Positive list

1. Navigate the tab to https://dashboard.geeksoffinance.com/screener (or click **Screener** in the left sidebar).
2. **Select the chosen screener.** The page usually opens on "Stock Screener". Click the small dropdown arrow next to the screener name at the top left (about (339, 107) in a 1439x840 viewport; confirm from a screenshot). The menu lists Create screen, Stock Screener, PCS screener and PMCC Screener.
   - Click the **name text** itself: "PCS screener" for PCS, "PMCC Screener" for PMCC.
   - **Never click the trash-can icons** at the right of each menu entry. They delete the saved screen.
   - Wait a few seconds, then take a screenshot and confirm that the title reads the chosen screener's name and the table has reloaded (the PCS screener has the GEX and Analysts' Rec filters active). If it doesn't, stop and tell the user.
3. The results table is **virtualized**: only about 20 rows are in the DOM at a time, so page text alone misses most of the list. Step-scroll the table container and collect every row:

```js
const c=document.querySelector('.MuiTableContainer-root');
const rows=new Map(); c.scrollTop=0; await new Promise(r=>setTimeout(r,600));
let stuck=0;
while(stuck<6){
  c.querySelectorAll('tbody tr').forEach(tr=>{const t=tr.innerText.replace(/\s+/g,' ').trim(); const sym=t.split(' ')[0]; if(sym) rows.set(sym,t);});
  const before=c.scrollTop; c.scrollTop+=Math.floor(c.clientHeight/2);
  await new Promise(r=>setTimeout(r,350));
  if(c.scrollTop===before){stuck++; await new Promise(r=>setTimeout(r,500));} else stuck=0;
}
c.querySelectorAll('tbody tr').forEach(tr=>{const t=tr.innerText.replace(/\s+/g,' ').trim(); const sym=t.split(' ')[0]; if(sym) rows.set(sym,t);});
window.__gexRows=[...rows.values()];
const counts={}; window.__gexRows.forEach(r=>{const m=r.match(/(Strongly Positive|Positive|Neutral|Negative|Strongly Negative) GEX/); const k=m?m[1]:'none'; counts[k]=(counts[k]||0)+1;});
JSON.stringify({count:rows.size, counts})
```

4. Keep only rows containing "Strongly Positive GEX". Store the symbols in page order (the table is sorted by Change % from highest to lowest):

```js
window.__syms=window.__gexRows.filter(r=>/Strongly Positive GEX/.test(r)).map(r=>r.split(' ')[0]);
window.__syms.length+': '+window.__syms.join(', ')
```

If the breakdown shows no GEX ratings at all (every row counted as "none"), the chosen screener's table isn't showing the GEX column: stop and tell the user rather than reporting an empty list.

Tell the user which screener was scanned, the total row count, the GEX-rating breakdown and the number of Strongly Positive symbols. Note that the list may be capped at 200 rows. Then **write the symbol list down in your own context**, because navigating to another page wipes the window variables.

## Part 2: Stocks > Valuation, check each symbol

1. Navigate to https://dashboard.geeksoffinance.com/stock-research (sidebar: **Stocks → Valuation**). Take a screenshot and find the ticker search field at the top left, next to the logo. It was at about (305, 95) in a 1439x840 viewport, but confirm the position from the screenshot.
2. Install the helpers once per page load:

```js
window.__res={};
window.__head=()=>{const m=document.body.innerText.match(/\n([A-Z.\-]{1,8})\n+[^\n]+\n+\$[\d,.]+\n+[^\n]*\([^\n]*%\)\n+([\s\S]*?)\n*VOLUME\n/); if(!m) return {}; const tag=m[2].split('\n').map(x=>x.trim()).filter(x=>x&&!/^[\d.]+%$/.test(x)).join(' / '); const e=tag&&[...document.querySelectorAll('p')].find(e=>e.innerText.trim()===tag&&e.getBoundingClientRect().top<150); return {htick:m[1],tag,color:e?getComputedStyle(e).color:''};};
window.__snap=()=>{const t=document.body.innerText; const i=t.indexOf('Last Price'); if(i<0) return null; const s=t.slice(Math.max(0,i-150), i+260);
 const tick=(s.match(/\n([A-Z.]{1,6})\n\n[^\n]+\n\nLast Price/)||[])[1];
 const gv=(s.match(/Geek Value:\s*\n\s*\$?([\d,.\-]+)/)||[])[1];
 const rating=(s.match(/\n((?:Extremely|Moderately|Slightly) (?:Undervalued|Overvalued)|Undervalued|Overvalued|Fairly Valued)\n/)||[])[1];
 const pct=(s.match(/\n([^\n]*based on the Geeks[^\n]*)/)||[])[1];
 return {tick,gv,rating,pct,...window.__head()};};
window.__clickSym=(sym)=>{const c=[...document.querySelectorAll('body *')].filter(e=>e.children.length===0&&e.innerText&&e.innerText.trim()===sym&&e.offsetParent).filter(e=>{const r=e.getBoundingClientRect();return r.top>100&&r.top<420&&r.left<600;}); if(!c.length) return 'none'; const li=c[0].closest('li,[role=option]')||c[0].parentElement; ['pointerdown','mousedown','pointerup','mouseup','click'].forEach(t=>li.dispatchEvent(new MouseEvent(t,{bubbles:true,cancelable:true,view:window}))); return 'clicked';};
window.__wait=async(sym)=>{const prev=window.__prev||{}; let s,last='',same=0; for(let k=0;k<40;k++){ await new Promise(r=>setTimeout(r,1000)); s=window.__snap(); const j=JSON.stringify(s); if(j===last) same++; else {same=0; last=j;} if(s&&s.tick===sym&&same>=4){ if(s.rating&&s.gv!==prev.gv){window.__prev=s; window.__res[sym]=s; return sym+': '+s.rating+' | GV '+s.gv+' | '+s.pct+' | '+(s.htick===sym?(s.tag||'no evaluation')+' '+s.color:'EVAL UNREAD');} if(!s.rating&&same>=8){window.__prev=s; window.__res[sym]={...s,rating:'NO RATING'}; return sym+': NO RATING';} } } window.__res[sym]={...s,stale:true}; window.__prev=s; return sym+': TIMEOUT '+JSON.stringify(s);};
window.__prev=window.__snap(); 'ok'
```

3. For each symbol, use real keyboard input. Setting the input's value through JS does not trigger the dropdown. Use mcp__claude-device__chrome_browser_batch with **4 symbols per batch**, because larger batches failed in the extension. **Send one batch per message and wait for its result before sending the next.** Several batches sent together in one message ran into each other in the same tab: most failed and the rest mixed one stock's results into another's. Repeat this per symbol:
   - computer triple_click on the ticker field
   - computer type `<SYM>`
   - computer wait 2
   - javascript_tool `window.__clickSym('<SYM>')`. This clicks the **exact** match. The first dropdown item is not always the exact match: typing "B" lists BTC-USD first.
   - javascript_tool `await window.__wait('<SYM>')`

   The wait helper only accepts a reading when all of these hold: the panel ticker matches, the Geek Value has changed from the previous stock's, and the panel has been stable for 4 seconds. The panel updates in stages, and early reads mixed one stock's rating with another's numbers.

   `tag` is the **evaluation** in the page header, to the right of the price and score %. Some stocks have none. Its color shows the site's own view of it. Seen so far: "Prime Opportunity" and "Asymmetric Upside" (green); "Moderate Upside" and "Speculative Upside" (blue); "Limited Upside", "Fully Priced" and "Neutral" (yellow); "Overpriced Risk" and "Value Trap Risk" (red). Hovering over it shows an explanation.

4. Edge cases:
   - **EVAL UNREAD:** the header could not be read for this symbol. If its rating passes the filter, zoom into the header (about region 180,60 to 950,150) and read the evaluation by eye before keeping or dropping it.
   - **Insufficient Data:** the header badge says "Insufficient Data" and Geek Value is blank. The helper returns NO RATING. Count these as having no rating and discard them.
   - **TIMEOUT:** usually two stocks in a row have the same values (for example CL and PG both showed 8% overvalued). Zoom into the panel (about region 990,160 to 1410,290) and read it by eye.
   - **A batch fails part-way:** a wait left running from the failed batch can later overwrite a result with another stock's data. Check that each `__res[sym].tick === sym` and redo any that don't match.
   - **Contradictory data:** sometimes the label and the percentage disagree (MU was "Moderately Undervalued" but "32% overvalued"). Go by the label, but flag it to the user.
5. When done, check `window.__syms`, or your own list, for symbols missing from `__res` and redo them. Re-check any borderline or odd results once.

## Filter and report

Keep a symbol if its rating label is **Fairly Valued or anything Undervalued** (Slightly, Moderately or Extremely). Discard Overvalued ratings of any degree and stocks with no rating. Go by the label, not the percentage: the site's labels don't follow a fixed percentage cutoff.

Then apply the evaluation:
- **Drop** any symbol whose evaluation contains "Value Trap" (the site's wording is "Value Trap Risk") or "Overpriced Risk". These are the only evaluations that remove a symbol.
- **Keep but flag for review** any other evaluation that isn't green (blue, yellow, orange, red, or color not found; list them by color, red first), and any green one whose wording sounds negative.
- No evaluation is neutral: keep the symbol, no flag.

```js
const keep={}, review=[], trap=[], unread=[]; Object.entries(window.__res).forEach(([s,r])=>{ if(r.tick!==s) return; const g=r.rating||''; if(!/Undervalued|Fairly Valued/.test(g)) return; if(r.htick!==s){unread.push(s); return;} if(/Value Trap|Overpriced Risk/i.test(r.tag)){trap.push(s+' ('+r.tag+')'); return;} (keep[g]=keep[g]||[]).push(s+' ('+(r.tag||'none')+')'); const [R,G,B]=(r.color.match(/\d+/g)||[1,0,0]).map(Number); if(r.tag&&!(G>R&&G>B)) review.push(s+' ('+r.tag+')');}); JSON.stringify({keep,review,trap,unread})
```

The user only cares about the symbols, and checks each stock's evaluation on the site before trading. Keep the report to plain ticker lists: **never put the evaluation text ("Speculative Upside", "Prime Opportunity" and so on) next to a symbol.** Report:
- which screener was scanned (PCS or PMCC)
- the count kept out of the Strongly Positive total
- the symbols grouped under Extremely Undervalued, Moderately Undervalued, Slightly Undervalued (if any) and Fairly Valued, each group in screener order, symbols only, comma-separated
- **Review these:** kept symbols with a possibly negative evaluation, symbols only, red ones first. If an evaluation's wording isn't listed in Part 2, say so in one line under the list
- **Dropped by evaluation:** symbols that passed the valuation rating but were removed for Value Trap Risk or Overpriced Risk, symbols only
- a short list of flags: no-rating symbols discarded, label/percentage contradictions, anything re-checked

This takes roughly 25 batches for about 100 symbols. Keep narration minimal while it runs.
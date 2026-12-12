# Report page template

Copy the HTML below into a new page, replace every placeholder with real numbers, and delete any sample rows.

````html
<!DOCTYPE html>
<!--
  Advraja report template. Copy this file, replace every {{placeholder}} with real numbers,
  repeat a <section class="topic ..."> block per topic, and delete topics that do not apply.
  Never publish with placeholders or sample rows left in.
  Topic classes: t-waste, t-growth, t-bids, t-budget, t-place, t-product, t-search, t-struct
-->
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>{{Account name}}: Amazon Ads report ({{period}})</title>
<style>
  :root{
    --bg:#ffffff; --fg:#1f2933; --muted:#667085; --line:#e4e7ec; --card:#ffffff;
    --good:#2E7D32; --good-bg:#E8F5E9; --warn:#EF6C00; --warn-bg:#FFF8E1;
    --bad:#C62828; --bad-bg:#FDECEA; --na:#667085; --na-bg:#F2F4F7;
  }
  @media (prefers-color-scheme: dark){
    :root{ --bg:#14181f; --fg:#e8ecf1; --muted:#9aa5b1; --line:#2a313c; --card:#1b212b;
      --good-bg:#16301b; --warn-bg:#3a2a10; --bad-bg:#3b1a1a; --na-bg:#232a35; }
  }
  *{box-sizing:border-box}
  body{margin:0;font:15px/1.5 system-ui,-apple-system,Segoe UI,Roboto,sans-serif;background:var(--bg);color:var(--fg)}
  .wrap{max-width:1040px;margin:0 auto;padding:20px 16px 56px}
  h1{font-size:22px;margin:0 0 4px}
  .sub{color:var(--muted);margin:0 0 16px}
  .strip{position:sticky;top:0;z-index:5;display:flex;gap:10px;flex-wrap:wrap;padding:10px 0;background:var(--bg);border-bottom:1px solid var(--line)}
  .kpi{flex:1 1 140px;border:1px solid var(--line);border-radius:12px;padding:8px 12px;background:var(--card)}
  .kpi b{display:block;font-size:18px}
  .kpi span{font-size:12px;color:var(--muted)}
  .headline{margin:18px 0 8px;padding:12px 14px;border-radius:12px;font-weight:600}
  .headline.bad{background:var(--bad-bg);color:var(--bad)}
  .headline.good{background:var(--good-bg);color:var(--good)}
  section.topic{margin:22px 0;border:1px solid var(--line);border-radius:14px;overflow:hidden;background:var(--card)}
  section.topic > header{padding:10px 14px;color:#fff;font-weight:700;display:flex;justify-content:space-between;gap:8px;flex-wrap:wrap}
  section.topic > header small{font-weight:500;opacity:.9}
  .t-waste  > header{background:#C62828} .t-waste  th{background:#FDECEA}
  .t-growth > header{background:#2E7D32} .t-growth th{background:#E8F5E9}
  .t-bids   > header{background:#1565C0} .t-bids   th{background:#E3F2FD}
  .t-budget > header{background:#EF6C00} .t-budget th{background:#FFF8E1}
  .t-place  > header{background:#6A1B9A} .t-place  th{background:#F3E5F5}
  .t-product> header{background:#00838F} .t-product th{background:#E0F7FA}
  .t-search > header{background:#283593} .t-search th{background:#E8EAF6}
  .t-struct > header{background:#37474F} .t-struct th{background:#ECEFF1}
  @media (prefers-color-scheme: dark){ section.topic th{filter:brightness(.35) saturate(1.2);} section.topic th{color:#fff} }
  .scroll{overflow-x:auto}
  table{border-collapse:collapse;width:100%;min-width:640px}
  th,td{padding:8px 10px;text-align:left;border-top:1px solid var(--line);white-space:nowrap}
  th{font-size:12px;text-transform:uppercase;letter-spacing:.03em;color:#1f2933}
  td.num,th.num{text-align:right;font-variant-numeric:tabular-nums}
  td.wrap{white-space:normal;min-width:180px}
  tr.total td{font-weight:700;background:var(--na-bg)}
  .chip{display:inline-block;padding:2px 9px;border-radius:999px;font-size:12px;font-weight:600}
  .ok{background:var(--good-bg);color:var(--good)} .mid{background:var(--warn-bg);color:var(--warn)}
  .low{background:var(--bad-bg);color:var(--bad)} .nodata{background:var(--na-bg);color:var(--na)}
  .act{border:1px solid var(--line)}
  .lock{color:var(--muted);font-size:12px}
  .maths{color:var(--muted);font-size:12px;white-space:normal}
  .note{margin:10px 14px 14px;color:var(--muted);font-size:13px}
  footer{margin-top:28px;color:var(--muted);font-size:12px}
</style>
</head>
<body>
<div class="wrap">
  <h1>{{Account name}}: Amazon Ads report</h1>
  <p class="sub">{{period}} · target ACoS {{target}}% · data till {{data_max_date}} · recent days are provisional</p>

  <div class="strip">
    <div class="kpi"><b>{{₹ spend}}</b><span>Spend</span></div>
    <div class="kpi"><b>{{₹ sales}}</b><span>Ad sales</span></div>
    <div class="kpi"><b><span class="chip {{ok|mid|low}}">{{ACoS %}}</span></b><span>ACoS</span></div>
    <div class="kpi"><b>{{orders}}</b><span>Orders</span></div>
    <div class="kpi"><b>{{₹ impact}}</b><span>Money at stake / month</span></div>
  </div>

  <div class="headline {{bad|good}}">{{One-line headline with the money number}}</div>

  <!-- Repeat one block per topic. Keep max 8 columns, max 15 rows, add a total row where it adds up. -->
  <section class="topic t-waste">
    <header><span>⛔ Paisa barbaad</span><small>{{N rows · ₹X/mahina}}</small></header>
    <div class="scroll">
      <table>
        <thead><tr>
          <th class="num">#</th><th>Product</th><th>Search term / keyword</th>
          <th class="num">Spend</th><th class="num">Orders</th><th class="num">ACoS</th><th>Action</th><th class="num">Bachat/mahina</th>
        </tr></thead>
        <tbody>
          <tr>
            <td class="num">{{1}}</td><td>{{Product …last4}}</td><td class="wrap">{{term}}<div class="maths">{{AOV × CVR × ACoS = ₹x}}</div></td>
            <td class="num">{{₹}}</td><td class="num">{{n}}</td>
            <td class="num"><span class="chip {{ok|mid|low|nodata}}">{{%|—}}</span></td>
            <td><span class="chip act">{{⛔ Negative}}</span></td><td class="num">{{₹}}</td>
          </tr>
          <!-- locked rows: <span class="lock">🔒 {{date}} tak lock</span> in the Action cell -->
          <tr class="total"><td></td><td>Total</td><td></td><td class="num">{{₹}}</td><td class="num">{{n}}</td><td></td><td></td><td class="num">{{₹}}</td></tr>
        </tbody>
      </table>
    </div>
    <p class="note">{{What was left alone and why, in one line.}}</p>
  </section>

  <footer>Advraja · numbers from synced Amazon reports (about 4 hours behind). Nothing in this report has been changed on your account.</footer>
</div>
</body>
</html>

````

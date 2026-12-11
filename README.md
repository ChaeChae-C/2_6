# 인공지능 업스킬링 6주차 실습 가이드
<!doctype html>
<html lang="ko">
<head><meta charset="UTF-8"><meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>인공지능 업스킬링 · 6회차 실습 가이드</title>
<link rel="preconnect" href="https://fonts.googleapis.com"><link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Nanum+Gothic:wght@400;700;800&family=Nanum+Gothic+Coding:wght@400;700&display=swap">
<style>
:root{
  --ground:#ffffff;
  --surface:#f6f8fb;
  --surface-2:#eceff4;
  --line:#dde1e8;
  --ink:#141c28;
  --ink-soft:#5c6675;
  --accent:#1b3252;
  --accent-deep:#0e1f38;
  --accent-soft:#e5eaf2;
  --mark-ink:#8a5206;
  --mark-bg:#fdf1dd;
  --mark-line:#e8c691;
  --ok:#1a6b48;
  --radius:14px;
  --step:1;
}
@media (prefers-color-scheme: dark){
  :root:not([data-theme="light"]){
    --ground:#12161d;--surface:#1a2029;--surface-2:#222a35;--line:#333d4b;
    --ink:#e8ecf2;--ink-soft:#a3aec0;--accent:#3d6aa3;--accent-deep:#5c8bc4;
    --accent-soft:#232f42;--mark-ink:#f2c684;--mark-bg:#3a2c14;--mark-line:#6b5124;--ok:#5cbd91;
  }
}
*{box-sizing:border-box}
body{
  margin:0;background:var(--ground);color:var(--ink);
  font-family:"Pretendard Variable","Pretendard","Nanum Gothic","Apple SD Gothic Neo","Malgun Gothic",sans-serif;
  font-size:calc(17px * var(--step));line-height:1.75;-webkit-text-size-adjust:100%;
}
.wrap{max-width:840px;margin:0 auto;padding:0 20px 80px}
.masthead{padding:44px 0 26px;border-bottom:2px solid var(--line)}
.eyebrow{font-size:.82em;font-weight:700;letter-spacing:.14em;color:var(--accent);margin:0 0 10px}
h1{font-size:2.1em;font-weight:800;line-height:1.25;margin:0 0 12px;letter-spacing:-.01em}
.lede{margin:0;color:var(--ink-soft);font-size:1.02em}
.lede strong{color:var(--ink)}
.toolbar{position:sticky;top:0;z-index:20;background:var(--ground);border-bottom:1px solid var(--line);padding:10px 0;margin-bottom:8px}
.toolbar-inner{max-width:840px;margin:0 auto;padding:0 20px;display:flex;flex-wrap:nowrap;gap:10px;align-items:center}
.jump{display:flex;gap:6px;flex-wrap:nowrap;flex:1 1 0;min-width:0;overflow-x:auto;scrollbar-width:none}
.jump::-webkit-scrollbar{display:none}
.jump a{flex:0 0 auto;padding:7px 13px;border-radius:999px;background:var(--surface);color:var(--ink-soft);text-decoration:none;font-size:.86em;font-weight:700;border:1px solid transparent;white-space:nowrap}
.jump a:hover,.jump a:focus-visible{background:var(--accent-soft);color:var(--accent-deep);border-color:var(--accent)}
.sizer{display:flex;align-items:center;gap:7px;flex:0 0 auto}
.sizer span{font-size:.82em;color:var(--ink-soft);font-weight:700}
.sizer button{width:38px;height:38px;border-radius:9px;border:1px solid var(--line);background:var(--surface);color:var(--ink);font-family:inherit;font-weight:800;cursor:pointer;font-size:1em;line-height:1}
section{margin-top:52px;scroll-margin-top:76px}
.sec-head{display:flex;align-items:baseline;gap:12px;margin-bottom:6px}
.sec-num{font-family:"Nanum Gothic Coding",monospace;font-size:1.5em;font-weight:700;color:var(--accent)}
h2{font-size:1.5em;font-weight:800;margin:0;letter-spacing:-.01em}
.sec-note{margin:0 0 22px;color:var(--ink-soft)}
.sub{font-size:1.18em;font-weight:800;margin:34px 0 12px;color:var(--accent-deep)}
.card{background:var(--surface);border:1px solid var(--line);border-radius:var(--radius);padding:22px 22px 20px;margin-bottom:18px}
.card h3{font-size:1.14em;font-weight:800;margin:0 0 8px}
.card p{margin:0 0 14px;color:var(--ink-soft)}
.card strong{color:var(--ink)}
pre{
  margin:0 0 14px;background:#1a2029 !important;color:#e8ecf2 !important;
  border:1px solid #333d4b;border-radius:10px;padding:18px;
  font-family:"Nanum Gothic Coding","D2Coding",monospace;font-size:.98em;line-height:1.85;
  white-space:pre-wrap;word-break:break-word;overflow-x:auto;
}
pre.long{max-height:22em;overflow-y:auto}
.ph{color:var(--mark-ink);font-weight:700;background:var(--mark-bg);box-shadow:inset 0 0 0 1px var(--mark-line);border-radius:4px;padding:1px 4px}
pre .ph{color:#f2c684;background:#3a2c14;box-shadow:inset 0 0 0 1px #6b5124}
button.copy{display:flex;align-items:center;justify-content:center;gap:9px;width:100%;min-height:58px;border:none;border-radius:10px;background:var(--accent);color:#fff;font-family:inherit;font-size:1.05em;font-weight:800;cursor:pointer}
button.copy:hover{background:var(--accent-deep)}
button.copy.done{background:var(--ok)}
button.copy .ico{font-family:"Nanum Gothic Coding",monospace;font-weight:700}
.chips{display:grid;gap:10px}
@media(min-width:620px){.chips{grid-template-columns:1fr 1fr}}
.chips.one{grid-template-columns:1fr}
button.chip{display:flex;align-items:center;justify-content:space-between;gap:10px;min-height:56px;padding:12px 16px;border:1px solid var(--line);border-radius:10px;background:var(--ground);color:var(--ink);font-family:"Nanum Gothic Coding",monospace;font-size:.96em;font-weight:700;text-align:left;cursor:pointer}
button.chip:hover{border-color:var(--accent);background:var(--accent-soft)}
button.chip.done{background:var(--ok);color:#fff;border-color:var(--ok)}
button.chip .tag{font-family:inherit;font-size:.82em;font-weight:700;opacity:.65;flex:0 0 auto}
.note{display:flex;gap:11px;background:var(--surface-2);border-radius:10px;padding:13px 15px;font-size:.94em;color:var(--ink-soft);margin-top:14px}
.note b{flex:0 0 auto;font-weight:800;color:var(--accent-deep)}
.note p{margin:0;color:inherit}
ol.steps{margin:0;padding:0;list-style:none;counter-reset:s}
ol.steps li{counter-increment:s;display:flex;gap:14px;align-items:flex-start;padding:11px 0;border-bottom:1px solid var(--line)}
ol.steps li:last-child{border-bottom:none}
ol.steps li::before{content:counter(s);flex:0 0 auto;width:30px;height:30px;border-radius:50%;background:var(--accent);color:#fff;font-family:"Nanum Gothic Coding",monospace;font-weight:700;display:flex;align-items:center;justify-content:center;font-size:.9em;margin-top:2px}
ol.steps b{font-weight:800}
.mlabel{display:block;font-weight:800;font-size:.9em;color:var(--accent-deep);margin:0 0 6px}
details.more{margin-top:16px;background:var(--ground);border:1px solid var(--line);border-radius:10px;overflow:hidden}
details.more summary{padding:15px 18px;font-weight:800;cursor:pointer;list-style:none;display:flex;justify-content:space-between;align-items:center}
details.more summary::-webkit-details-marker{display:none}
details.more summary::after{content:'＋';font-weight:800;color:var(--accent)}
details.more[open] summary{border-bottom:1px solid var(--line)}
details.more[open] summary::after{content:'－'}
.more-body{padding:16px 18px 18px}
.banner{display:flex;flex-wrap:wrap;gap:8px 16px;align-items:center;background:var(--surface-2);border-radius:var(--radius);padding:16px 20px;margin-top:24px}
.banner .label{font-weight:800;font-size:.9em;color:var(--accent-deep)}
.banner .addr{font-family:"Nanum Gothic Coding",monospace;font-weight:700;font-size:1.08em}
.tbl{width:100%;border-collapse:collapse;font-size:.95em;background:var(--ground);border-radius:10px;overflow:hidden}
.tbl th,.tbl td{border-bottom:1px solid var(--line);padding:10px 12px;text-align:left;vertical-align:top}
.tbl th{background:var(--accent-soft);color:var(--accent-deep);font-weight:800}
.tbl tr:last-child td{border-bottom:none}
.tbl td:first-child{font-weight:800;white-space:nowrap}
.tbl-wrap{overflow-x:auto;border:1px solid var(--line);border-radius:10px}
.qr-row{display:flex;flex-wrap:wrap;gap:10px}
.qr-row input{flex:1 1 240px;min-height:52px;padding:12px;border:1px solid var(--line);border-radius:10px;background:var(--ground);color:var(--ink);font-family:inherit;font-size:1em}
.qr-row button{min-height:52px;padding:0 20px;border:none;border-radius:10px;background:var(--accent);color:#fff;font-family:inherit;font-weight:800;font-size:1em;cursor:pointer}
#qrcode{margin-top:18px}
#qrcode img,#qrcode canvas{background:#fff;padding:10px;border-radius:8px}
footer{margin-top:60px;padding-top:22px;border-top:1px solid var(--line);color:var(--ink-soft);font-size:.9em}
@media (prefers-reduced-motion: no-preference){
  button.copy,button.chip{transition:background .15s ease,border-color .15s ease}
}
.answer{display:flex;gap:11px;background:var(--mark-bg);border:1px solid var(--mark-line);border-radius:10px;padding:13px 15px;font-size:.94em;margin-top:14px}
.answer b{flex:0 0 auto;font-weight:800;color:var(--mark-ink)}
.answer p{margin:0;color:var(--ink)}
.answer strong{color:var(--mark-ink)}
.linkbtn{display:flex;align-items:center;justify-content:center;min-height:58px;border-radius:10px;margin:0 0 18px;background:var(--accent);color:#fff;font-weight:800;font-size:1.05em;text-decoration:none;text-align:center;padding:8px 14px}
.linkbtn:hover{background:var(--accent-deep)}

.quick-links{display:flex;flex-wrap:wrap;gap:10px;margin:14px 0 0}
.quick-links a{font-weight:800;border:1px solid var(--line);border-radius:10px;background:var(--ground);padding:9px 14px;color:var(--accent-deep);text-decoration:none}
.quick-links a:hover{border-color:var(--accent)}
.jump a:focus-visible,button:focus-visible,summary:focus-visible,a:focus-visible,input:focus-visible{outline:3px solid var(--mark-line);outline-offset:3px}
.checklist{margin:0;padding:0;list-style:none}
.checklist li{border-bottom:1px solid var(--line);padding:10px 0}
.checklist li:last-child{border:0}
.checklist label{display:flex;align-items:flex-start;gap:12px;cursor:pointer}
.checklist input{accent-color:var(--accent);width:22px;height:22px;flex:0 0 22px;margin:3px 0 0}
@media(max-width:500px){.sec-head{flex-wrap:wrap;gap:3px 10px}.toolbar-inner{padding:0 12px}.sizer span{display:none}.card{padding:18px 16px}.tbl td:first-child{white-space:normal}}
@media print{.toolbar,.copy,.chip,.qr-row,#qrcode,.quick-links{display:none!important}.wrap{max-width:none;padding:0}.card{break-inside:avoid}pre{max-height:none!important;overflow:visible}}
</style></head><body>
<div class="toolbar"><div class="toolbar-inner"><nav class="jump" aria-label="바로가기"><a href="#s0">0 시작하기</a><a href="#s1">1 데이터 분석</a><a href="#p1">실습 1 가계부</a><a href="#p2">실습 2 공개 데이터</a><a href="#p3">실습 3 지하철</a><a href="#s2">2 6주 돌아보기</a><a href="#s3">3 AI 윤리</a><a href="#s4">종합 실습</a></nav>
<div class="sizer"><span>글자</span><button type="button" id="smaller" aria-label="글자 작게">－</button><button type="button" id="bigger" aria-label="글자 크게">＋</button></div>
</div></div>
<div class="wrap"><header class="masthead"><p class="eyebrow">교육 프로그램 · 6회차 (마지막 시간)</p><h1>AI와 일상, AI와 업무</h1>
<p class="lede">오늘 쓸 프롬프트가 순서대로 담겨 있습니다. <strong>복사하기 버튼</strong>을 누르면 문장이 복사됩니다. 그대로 붙여 넣어 실습하고, <span class="ph">[노란 칸]</span>은 내 내용으로 바꿔 보세요.</p></header>
<section id="s0"><div class="sec-head"><span class="sec-num">0</span><h2>시작하기</h2></div><p class="sec-note">프롬프트 쓰는 방법과 오늘 수업의 순서입니다.</p>
<div class="card"><h3>프롬프트 쓰는 순서</h3><ol class="steps"><li><span><b>복사하기</b> 버튼을 누릅니다.</span></li><li><span>AI 대화창을 누르고 <b>Ctrl + V</b>로 붙여 넣습니다.</span></li><li><span><b>[노란 칸]</b>이 있으면 내 내용으로 바꾸고 대괄호도 지웁니다. 그대로 실습할 때는 예시를 사용해도 됩니다.</span></li><li><span><b>엔터</b>를 누르고 AI의 답을 기다립니다.</span></li></ol><div class="note"><b>TIP</b><p>타자가 힘들 때는 대화창의 마이크 모양 버튼을 눌러 말로 입력해 보세요.</p></div></div>
<div class="card"><h3>오늘의 순서</h3><ol class="steps"><li><span><b>AI를 활용한 데이터 분석</b> — 가계부 · 공개 데이터 · 서울 지하철</span></li><li><span><b>6주, 배운 것을 한눈에</b> — 1~6주 다시 보기</span></li><li><span><b>나를 위한 AI 윤리</b> — 의심하기 · 확인하기 · 지키기</span></li><li><span><b>종합 실습</b> — AI 안전 지킴이 캠페인 만들기</span></li></ol></div>
<div class="card"><h3>수업 준비</h3><ol class="steps"><li><span>크롬에서 <b>구글 계정</b>에 로그인합니다.</span></li><li><span>Gemini를 열어 새 채팅을 시작합니다.</span></li><li><span>실습 1과 3에 쓰는 엑셀 파일은 강사가 안내한 실습 사이트에서 내려받습니다.</span></li></ol><div class="quick-links"><a href="https://gemini.google.com/" target="_blank" rel="noopener noreferrer">Gemini 열기 ↗</a><a href="https://bit.ly/업스킬링2" target="_blank" rel="noopener noreferrer">실습 사이트 ↗</a></div></div>
</section>
<section id="s1"><div class="sec-head"><span class="sec-num">1</span><h2>AI를 활용한 데이터 분석</h2></div><p class="sec-note">기록을 보고 궁금한 것의 답을 찾는 일, 그것이 데이터 분석입니다.</p>
<div class="card"><h3>데이터와 분석</h3><div class="tbl-wrap"><table class="tbl"><thead><tr><th scope="col">용어</th><th scope="col">뜻</th></tr></thead><tbody><tr><td>데이터</td><td>기록해 둔 사실과 숫자 — 영수증, 가계부, 걸음 수</td></tr><tr><td>분석</td><td>기록에 질문을 던져 답을 찾는 것 — 이번 달 식비는 얼마일까?</td></tr></tbody></table></div><div class="note"><b>기억하기</b><p><strong>데이터 + 좋은 질문 = 분석</strong></p></div></div>
<div class="card"><h3>표 읽는 법</h3><div class="tbl-wrap"><table class="tbl"><thead><tr><th scope="col">날짜</th><th scope="col">요일</th><th scope="col">분류</th><th scope="col">내용</th><th scope="col">금액</th></tr></thead><tbody><tr><td>10/1</td><td>목</td><td>식비</td><td>시장 장보기</td><td>32,000원</td></tr><tr><td>10/2</td><td>금</td><td>교통</td><td>교통카드 충전</td><td>20,000원</td></tr><tr><td>10/3</td><td>토</td><td>식비</td><td>가족 외식</td><td>58,000원</td></tr></tbody></table></div><div class="note"><b>기억하기</b><p>가로 한 줄 = 기록 하나, 세로 한 칸 = 항목입니다.</p></div></div>
<div class="card"><h3>데이터에 던지는 질문 4가지</h3><div class="tbl-wrap"><table class="tbl"><thead><tr><th scope="col">질문</th><th scope="col">예시</th><th scope="col">어울리는 그래프</th></tr></thead><tbody><tr><td>① 얼마나?</td><td>합계 · 평균</td><td>숫자 하나</td></tr><tr><td>② 무엇이 제일?</td><td>순위</td><td>막대그래프</td></tr><tr><td>③ 어떻게 변했나?</td><td>시간에 따른 변화</td><td>꺾은선그래프</td></tr><tr><td>④ 무엇과 다른가?</td><td>평일과 주말 비교</td><td>막대그래프</td></tr></tbody></table></div></div>
<div class="card"><h3>오늘 실습의 다섯 단계</h3><ol class="steps"><li><span><b>넣기</b> — 파일 올리기</span></li><li><span><b>읽기</b> — 어떤 표인지 설명 듣기</span></li><li><span><b>질문</b> — 네 가지로 묻고 그래프로 그리기</span></li><li><span><b>확인</b> — AI 계산을 원래 자료와 맞춰 보기</span></li><li><span><b>결론</b> — 무엇을 할지 내가 정하기</span></li></ol><div class="note"><b>기억하기</b><p>계산은 AI에게, 질문 · 확인 · 판단은 내가 합니다.</p></div></div>
</section>
<section id="p1"><div class="sec-head"><span class="sec-num">실습 1</span><h2>우리 집 가계부 6개월 돌아보기</h2></div><p class="sec-note">2026년 5월~10월, 256줄의 가상 가계부입니다. 반년 동안 어디로, 언제, 얼마나 돈이 나갔는지 알아봅니다.</p>
<h3 class="sub">① 넣기 · 읽기</h3>
<div class="card"><h3>실습 파일 준비</h3><ol class="steps"><li><span>실습 사이트에서 <b>가계부_5월-10월.xlsx</b>를 내려받습니다.</span></li><li><span>Gemini의 <b>＋</b> 버튼에서 파일 업로드를 선택합니다.</span></li><li><span>다운로드 폴더에서 파일을 고르고 아래 프롬프트를 붙여 넣습니다.</span></li></ol><div class="note"><b>기억하기</b><p>가상의 가계부로 연습합니다. 실제 가계부에는 개인정보가 들어 있을 수 있습니다.</p></div></div>
<div class="card"><h3>파일의 내용 이해하기</h3><pre data-copy>올린 파일은 우리 집 5월부터 10월까지의 가계부야. 아직 계산은 하지 말고, 이 표가 어떤 내용인지 세 줄로 쉽게 설명해줘.</pre><button class="copy" type="button"><span class="ico" aria-hidden="true">⧉</span>복사하기</button><div class="answer"><b>확인 포인트</b><p>6개월, 날짜·요일·분류·내용·금액, 식비·공과금 등 6가지 분류가 나오는지 확인합니다.</p></div></div>
<h3 class="sub">② 질문 4가지로 분석하기</h3>
<div class="card"><h3>질문 ① 얼마나? · 6개월 총지출과 평균</h3><pre data-copy>6개월 동안 모두 얼마를 썼는지, 한 달 평균은 얼마인지 알려줘. 큰 숫자로 한눈에 보이게 정리해줘.</pre><button class="copy" type="button"><span class="ico" aria-hidden="true">⧉</span>복사하기</button><div class="answer"><b>확인 포인트</b><p>교안 기준 총지출 약 <strong>862만 원</strong>, 한 달 평균 약 <strong>144만 원</strong>.</p></div></div>
<div class="card"><h3>질문 ② 무엇이 제일? · 분류별 지출 순위</h3><pre data-copy>분류별로 얼마를 썼는지 많은 순서대로 표로 정리하고, 막대그래프로 그려줘.</pre><button class="copy" type="button"><span class="ico" aria-hidden="true">⧉</span>복사하기</button><div class="answer"><b>확인 포인트</b><p>교안 기준 식비(약 327만 원), 공과금(241만 원), 교통(126만 원), 문화(101만 원), 의료(41만 원), 선물·경조사(26만 원) 순서입니다.</p></div></div>
<div class="card"><h3>더 물어보기 · 가장 큰 지출 한 건</h3><pre data-copy>한 번에 가장 많이 쓴 기록은 뭐야?</pre><button class="copy" type="button"><span class="ico" aria-hidden="true">⧉</span>복사하기</button><div class="answer"><b>확인 포인트</b><p>교안 기준 8월 관리비 20만 원. 분류별 총액 1위와 한 번의 지출 1위는 다릅니다.</p></div></div>
<div class="card"><h3>질문 ③ 어떻게 변했나? · 월별 지출 변화</h3><pre data-copy>월별 총지출을 구해서 5월부터 10월까지 꺾은선그래프로 그려줘. 가장 많이 쓴 달은 왜 많았는지도 알려줘.</pre><button class="copy" type="button"><span class="ico" aria-hidden="true">⧉</span>복사하기</button><div class="answer"><b>확인 포인트</b><p>교안 기준 131 → 135 → 148 → <strong>156</strong> → 150 → 142만 원. 8월이 가장 많고 휴가 비용, 전기요금 등이 있습니다.</p></div></div>
<div class="card"><h3>더 물어보기 · 전기요금의 변화</h3><pre data-copy>전기요금만 따로 꺾은선그래프로 그려줘.</pre><button class="copy" type="button"><span class="ico" aria-hidden="true">⧉</span>복사하기</button><div class="answer"><b>확인 포인트</b><p>7~8월에 올라갔다가 내려가는지 살펴보세요.</p></div></div>
<div class="card"><h3>질문 ④ 무엇과 다른가? · 평일과 주말 비교</h3><pre data-copy>평일과 주말의 하루 평균 지출을 비교해서 막대그래프로 그려줘. 평일과 주말이 각각 며칠인지도 알려줘.</pre><button class="copy" type="button"><span class="ico" aria-hidden="true">⧉</span>복사하기</button><div class="answer"><b>확인 포인트</b><p>교안 기준 주말 약 7.9만 원(53일), 평일 약 3.4만 원(131일). 주말이 약 2.4배입니다. 지출이 없는 날도 포함해 계산했는지 확인합니다.</p></div></div>
<div class="card"><h3>더 물어보기 · 주말 지출</h3><pre data-copy>주말에는 주로 무엇에 돈을 썼어?</pre><button class="copy" type="button"><span class="ico" aria-hidden="true">⧉</span>복사하기</button></div>
<h3 class="sub">③ 확인하기 · AI 계산 맞춰 보기</h3>
<div class="card"><h3>방법 1. 아는 숫자와 맞춰 보기</h3><p>월별 합계 표와 그래프 숫자가 같은지 확인합니다. 8월이 약 156만 원으로 가장 많았나요?</p></div>
<div class="card"><h3>방법 2. 계산 근거 요청하기</h3><pre data-copy>8월 교통비를 어떤 기록으로 더했는지 하나씩 보여줘.</pre><button class="copy" type="button"><span class="ico" aria-hidden="true">⧉</span>복사하기</button><div class="answer"><b>확인 포인트</b><p>교안 기준 KTX 96,000원 × 2 + 교통카드 20,000원 × 5 = <strong>292,000원</strong>. 엑셀에서 7줄을 찾아 직접 더해 보세요.</p></div></div>
<h3 class="sub">④ 결론 · 연말 계획 정하기</h3>
<div class="card"><h3>연말에 돈을 아끼는 방법</h3><pre data-copy>지금까지 분석한 내용을 바탕으로, 11월과 12월에 돈을 아낄 수 있는 방법 3가지를 알려줘.</pre><button class="copy" type="button"><span class="ico" aria-hidden="true">⧉</span>복사하기</button><div class="note"><b>기억하기</b><p>AI의 제안 중 우리 집이라면 할 수 있는 것 한 가지를 직접 고릅니다. 예: 주말 외식 횟수 정하기, 겨울 난방비 미리 대비하기.</p></div></div>
<details class="more"><summary>네 가지 질문으로 찾은 답 (교안 기준)</summary><div class="more-body"><div class="tbl-wrap"><table class="tbl"><thead><tr><th scope="col">질문</th><th scope="col">찾은 답</th></tr></thead><tbody><tr><td>얼마나?</td><td>6개월 862만 원, 한 달 약 144만 원</td></tr><tr><td>무엇이 제일?</td><td>식비 1위</td></tr><tr><td>어떻게 변했나?</td><td>8월 지출 최고</td></tr><tr><td>무엇과 다른가?</td><td>주말이 평일의 약 2.4배</td></tr></tbody></table></div></div></details>
</section>
<section id="p2"><div class="sec-head"><span class="sec-num">실습 2</span><h2>공개 데이터로 직접 물어보기</h2></div><p class="sec-note">이번에는 파일을 올리지 않고 나라·기관이 공개한 자료를 AI에게 찾아 달라고 합니다. Gemini에서 새 채팅을 여세요.</p>
<div class="card"><h3>예시 ① 환율은 어떻게 변했을까?</h3><pre data-copy>2025년 1월부터 2026년 9월까지 원/달러 환율의 월평균을 표로 정리하고, 꺾은선그래프로 그려줘. 어디서 찾은 자료인지 출처도 알려줘.</pre><button class="copy" type="button"><span class="ico" aria-hidden="true">⧉</span>복사하기</button><div class="answer"><b>확인 포인트</b><p>한국은행 등 공식 기관이 출처인지, 기간이 맞는지, 한 달의 숫자를 직접 찾아 맞춰 봅니다.</p></div></div>
<div class="card"><h3>더 물어보기 · 환율 최고와 최저</h3><pre data-copy>환율이 가장 높았던 달과 낮았던 달은 언제야? 그때 무슨 일이 있었는지도 알려줘.</pre><button class="copy" type="button"><span class="ico" aria-hidden="true">⧉</span>복사하기</button></div>
<div class="card"><h3>예시 ② 서울 미세먼지, 언제 심했을까?</h3><pre data-copy>2025년 서울의 월별 미세먼지(PM10) 평균 농도를 표로 정리하고, 꺾은선그래프로 그려줘. 출처도 알려줘.</pre><button class="copy" type="button"><span class="ico" aria-hidden="true">⧉</span>복사하기</button><div class="answer"><b>확인 포인트</b><p>에어코리아(한국환경공단)나 서울시 자료인지, 단위가 ㎍/㎥인지 확인하세요.</p></div></div>
<div class="card"><h3>더 물어보기 · 계절별 미세먼지 비교</h3><pre data-copy>봄(3~5월)과 여름(6~8월)의 미세먼지를 비교해서 막대그래프로 그려줘. 왜 차이가 나는지도 알려줘.</pre><button class="copy" type="button"><span class="ico" aria-hidden="true">⧉</span>복사하기</button><div class="note"><b>기억하기</b><p>보통 봄이 높고 여름이 낮지만, 이번 자료의 실제 수치와 근거를 직접 확인합니다.</p></div></div>
<h3 class="sub">AI가 찾아온 숫자 확인하기</h3>
<div class="card"><h3>세 가지 확인 순서</h3><ol class="steps"><li><span><b>출처 묻기</b> — 어느 기관 자료인지, 링크가 있는지</span></li><li><span><b>기간·단위 보기</b> — 내가 물은 기간과 단위가 맞는지</span></li><li><span><b>하나만 직접 찾기</b> — 공식 자료에서 한 달 숫자를 맞춰 보기</span></li></ol></div>
<div class="card"><h3>출처가 없으면 이렇게 물어보세요</h3><pre data-copy>이 자료의 출처와 링크를 알려줘. 찾지 못한 숫자는 추측하지 말고 모른다고 해줘.</pre><button class="copy" type="button"><span class="ico" aria-hidden="true">⧉</span>복사하기</button><div class="note"><b>기억하기</b><p>출처를 대지 못하는 숫자는 쓰지 않습니다.</p></div></div>
<h3 class="sub">스스로 해보기</h3>
<div class="card"><h3>내 주제로 분석하기</h3><p>노란 칸을 바꿔 보세요. 예: 휘발유 가격 / 2025년 1월부터 지금까지.</p><pre data-copy>[주제]에 대한 공개 자료를 찾아서, [기간] 동안 어떻게 변했는지 표와 꺾은선그래프로 정리해줘. 출처도 알려줘.</pre><button class="copy" type="button"><span class="ico" aria-hidden="true">⧉</span>복사하기</button></div>
<div class="card"><h3>질문 4가지로 이어 묻기</h3><div class="chips one"><button type="button" class="chip" data-copy="기간 동안 평균은 얼마야?">기간 동안 평균은 얼마야?<span class="tag">복사</span></button><button type="button" class="chip" data-copy="가장 높았던 때와 낮았던 때는 언제야?">가장 높았던 때와 낮았던 때는 언제야?<span class="tag">복사</span></button><button type="button" class="chip" data-copy="시간에 따라 어떻게 변했어?">시간에 따라 어떻게 변했어?<span class="tag">복사</span></button><button type="button" class="chip" data-copy="두 기간을 비교해서 막대그래프로 그려줘.">두 기간을 비교해서 막대그래프로 그려줘.<span class="tag">복사</span></button></div><div class="note"><b>기억하기</b><p>그래프를 옆 사람에게 보여 주며 한 줄 결론을 이야기해 보세요.</p></div></div>
</section>
<section id="p3"><div class="sec-head"><span class="sec-num">실습 3</span><h2>서울 지하철 10월 읽기</h2></div><p class="sec-note">2026년 10월 서울 지하철 1~8호선 역별·시간대별 이용인원(16,886줄)을 분석합니다. 출처: 교안에 제시된 서울교통공사 자료.</p>
<h3 class="sub">① 넣기 · 읽기</h3>
<div class="card"><h3>실습 파일 준비</h3><ol class="steps"><li><span>실습 사이트에서 <b>(홈페이지) 2026년 10월 역별 시간대별 이용인원.xlsx</b>를 내려받습니다.</span></li><li><span>Gemini에서 새 채팅을 열고 <b>＋ → 파일 업로드</b>를 선택합니다.</span></li><li><span>다운로드 폴더에서 지하철 엑셀 파일을 올리고 아래 프롬프트를 보냅니다.</span></li></ol></div>
<div class="card"><h3>파일의 내용 이해하기</h3><pre data-copy>올린 파일은 2026년 10월 서울 지하철 1~8호선의 역별·시간대별 이용인원이야. 아직 계산은 하지 말고, 이 표가 어떤 내용인지 세 줄로 쉽게 설명해줘.</pre><button class="copy" type="button"><span class="ico" aria-hidden="true">⧉</span>복사하기</button><div class="answer"><b>확인 포인트</b><p>10월 31일치, 1~8호선, 날짜·호선·역명·승차/하차·시간대가 나오는지 확인합니다.</p></div></div>
<h3 class="sub">② 질문 4가지로 분석하기</h3>
<div class="card"><h3>질문 ① 얼마나? · 총 승차 인원</h3><pre data-copy>10월 한 달 동안 지하철을 탄 사람(승차)이 모두 몇 명인지, 하루 평균은 몇 명인지 알려줘. 큰 숫자로 한눈에 보이게 정리해줘.</pre><button class="copy" type="button"><span class="ico" aria-hidden="true">⧉</span>복사하기</button><div class="answer"><b>확인 포인트</b><p>교안 기준 승차 합계 약 <strong>1억 4,442만 명</strong>, 하루 평균 약 466만 명(31일). 승차와 하차를 중복해서 합치지 않았는지 확인합니다.</p></div></div>
<div class="card"><h3>질문 ② 무엇이 제일? · 승차 인원 상위 역</h3><pre data-copy>10월 승차 인원이 많은 역 5곳을 막대그래프로 그려줘. 같은 이름의 역은 호선을 합쳐줘.</pre><button class="copy" type="button"><span class="ico" aria-hidden="true">⧉</span>복사하기</button><div class="answer"><b>확인 포인트</b><p>교안 기준 잠실(송파구청) 313만 명, 서울역 311만 명, 홍대입구 233만 명, 강남 233만 명, 고속터미널 224만 명.</p></div></div>
<div class="card"><h3>더 물어보기 · 호선별 순위</h3><pre data-copy>호선별로 나눠서 다시 순위를 매겨줘.</pre><button class="copy" type="button"><span class="ico" aria-hidden="true">⧉</span>복사하기</button><div class="answer"><b>확인 포인트</b><p>교안 기준 서울역(1호선) 약 270만 명이 1위. 역을 묶는 기준에 따라 순위가 달라집니다.</p></div></div>
<div class="card"><h3>질문 ③ 어떻게 변했나? · 시간대별 변화</h3><pre data-copy>시간대별 하루 평균 승차 인원과 하차 인원을 꺾은선그래프 두 줄로 그려줘. 가장 붐비는 시간은 언제야?</pre><button class="copy" type="button"><span class="ico" aria-hidden="true">⧉</span>복사하기</button><div class="answer"><b>확인 포인트</b><p>교안 기준 승차 최고 18~19시 약 48만 명, 하차 최고 08~09시 약 50만 명.</p></div></div>
<div class="card"><h3>더 물어보기 · 날짜별 변화</h3><pre data-copy>날짜별로 그려줘. 유난히 적은 날은 왜 그래?</pre><button class="copy" type="button"><span class="ico" aria-hidden="true">⧉</span>복사하기</button><div class="answer"><b>확인 포인트</b><p>일요일과 공휴일(3·5·9일)에 이용인원이 줄었는지 살펴봅니다.</p></div></div>
<div class="card"><h3>질문 ④ 무엇과 다른가? · 평일과 주말·공휴일 비교</h3><pre data-copy>평일과 주말·공휴일 하루 평균 승차를 막대그래프로 비교해줘. 10월 5일·9일은 공휴일이야.</pre><button class="copy" type="button"><span class="ico" aria-hidden="true">⧉</span>복사하기</button><div class="answer"><b>확인 포인트</b><p>교안 기준 평일 약 527만 명(20일), 주말·공휴일 약 355만 명(11일). 평일이 약 1.5배입니다.</p></div></div>
<div class="card"><h3>더 물어보기 · 붐비는 시간 비교</h3><pre data-copy>각각 며칠이야? 붐비는 시간도 달라?</pre><button class="copy" type="button"><span class="ico" aria-hidden="true">⧉</span>복사하기</button><div class="note"><b>기억하기</b><p>공휴일을 평일로 세면 결과가 달라집니다. 비교 조건을 정확히 말하세요.</p></div></div>
<h3 class="sub">③ 확인하기 · AI 계산 맞춰 보기</h3>
<div class="card"><h3>방법 1. 원래 표와 맞춰 보기</h3><p>엑셀 첫 줄의 10월 1일 서울역(1호선) 승차 합계는 교안 기준 <strong>88,325명</strong>입니다.</p></div>
<div class="card"><h3>방법 2. 원래 기록 확인 요청</h3><pre data-copy>10월 1일 서울역 1호선 승차 인원을 원래 표에서 찾아 시간대별로 그대로 보여줘.</pre><button class="copy" type="button"><span class="ico" aria-hidden="true">⧉</span>복사하기</button><div class="answer"><b>확인 포인트</b><p>교안 기준 08~09시 8,924명, 18~19시 11,051명, 합계 88,325명. 원래 표와 비교하세요.</p></div></div>
<h3 class="sub">④ 결론 · 나는 언제 지하철을 탈까?</h3>
<div class="card"><h3>덜 붐비게 타는 방법</h3><pre data-copy>지금까지 분석한 내용을 바탕으로, 덜 붐비게 지하철을 타는 방법 3가지를 알려줘.</pre><button class="copy" type="button"><span class="ico" aria-hidden="true">⧉</span>복사하기</button></div>
<div class="card"><h3>내가 자주 가는 역 알아보기</h3><pre data-copy>[역 이름] 역 시간대별 승하차를 꺾은선으로 그려줘.</pre><button class="copy" type="button"><span class="ico" aria-hidden="true">⧉</span>복사하기</button><div class="note"><b>기억하기</b><p>전체 지하철 결과와 내가 자주 타는 역의 결과는 다를 수 있습니다.</p></div></div>
<details class="more"><summary>네 가지 질문으로 찾은 답 (교안 기준)</summary><div class="more-body"><div class="tbl-wrap"><table class="tbl"><thead><tr><th scope="col">질문</th><th scope="col">찾은 답</th></tr></thead><tbody><tr><td>얼마나?</td><td>10월 승차 1억 4,442만 명, 하루 약 466만 명</td></tr><tr><td>무엇이 제일?</td><td>잠실(송파구청) 1위</td></tr><tr><td>어떻게 변했나?</td><td>18~19시 승차 최고, 08~09시 하차 최고</td></tr><tr><td>무엇과 다른가?</td><td>평일이 주말·공휴일의 약 1.5배</td></tr></tbody></table></div></div></details>
</section>
<section id="s2"><div class="sec-head"><span class="sec-num">2</span><h2>6주, 배운 것을 한눈에</h2></div><p class="sec-note">도구가 달라도 원하는 것을 정확히 말하고, 결과를 확인하는 일은 같습니다.</p>
<div class="card"><h3>6주 동안 이렇게 걸어왔습니다</h3><div class="tbl-wrap"><table class="tbl"><thead><tr><th scope="col">주차</th><th scope="col">핵심</th><th scope="col">해 본 것</th></tr></thead><tbody><tr><td>1주 · 글과 그림</td><td>조건을 적으면 결과가 달라집니다</td><td>역할·맥락·형식·예시 · 캐릭터 · Vrew</td></tr><tr><td>2주 · AI 비서</td><td>한 번 알려 두면 기억합니다</td><td>사진 보여 주고 묻기 · 미니어처 · Gems</td></tr><tr><td>3주 · 노래와 앱</td><td>말로 주고받으며 고칩니다</td><td>응원가(Suno) · 명함 · Canvas</td></tr><tr><td>4주 · 맞춤 AI와 짧은 글</td><td>내 방식대로 답하게 합니다</td><td>개인 설정 · 요약·번역 · 안내 문자 · 인사 카드</td></tr><tr><td>5주 · 긴 글과 내 자료</td><td>내 이야기를 주고 함께 완성합니다</td><td>Claude 글쓰기 · Gemini Notebook(RAG)</td></tr><tr><td>6주 · 데이터와 윤리</td><td>숫자를 확인하고 책임 있게 씁니다</td><td>데이터 분석 · 윤리 · 종합 실습</td></tr></tbody></table></div></div>
<div class="card"><h3>6주 내내 쓴 질문 습관 다섯 가지</h3><ol class="steps"><li><span><b>역할 · 맥락 · 형식 · 예시</b>를 넣습니다.</span></li><li><span><b>[대괄호]</b>만 바꾸어 다시 씁니다.</span></li><li><span><b>한 번 알려 두고</b> 필요할 때 부릅니다.</span></li><li><span><b>AI가 먼저 묻게</b> 합니다.</span></li><li><span><b>고칠 곳만 짚어</b> 말합니다.</span></li></ol><div class="note"><b>기억하기</b><p>AI는 만들고, 나는 고르고 확인합니다.</p></div></div>
<div class="card"><h3>필요한 것부터 물어보게 하기</h3><pre data-copy>시작하기 전에 필요한 것 세 가지만 물어봐.</pre><button class="copy" type="button"><span class="ico" aria-hidden="true">⧉</span>복사하기</button></div>
<div class="card"><h3>원하는 부분만 고쳐 달라고 하기</h3><pre data-copy>두 번째 문단만 더 짧게 고쳐줘. 나머지는 그대로 둬.</pre><button class="copy" type="button"><span class="ico" aria-hidden="true">⧉</span>복사하기</button></div>
<details class="more"><summary>집에서도 계속 쓰는 법</summary><div class="more-body"><div class="tbl-wrap"><table class="tbl"><thead><tr><th scope="col">하고 싶은 일</th><th scope="col">이렇게 해 보세요</th></tr></thead><tbody><tr><td>여행·모임 계획</td><td>역할·맥락·형식·예시로 질문</td></tr><tr><td>매일 반복되는 질문</td><td>Gemini Gems(비서) 만들기</td></tr><tr><td>축하 노래</td><td>Gemini 가사 → Suno</td></tr><tr><td>생활 계산·체크 앱</td><td>Gemini Canvas</td></tr><tr><td>단톡방 안내·인사 카드</td><td>안내문 프롬프트 + 이미지</td></tr><tr><td>긴 글·후기</td><td>Claude 프로젝트 4단계</td></tr><tr><td>공부 자료 정리</td><td>Gemini Notebook</td></tr><tr><td>가계부·생활 데이터</td><td>질문 4가지로 분석</td></tr></tbody></table></div></div></details>
</section>
<section id="s3"><div class="sec-head"><span class="sec-num">3</span><h2>나를 위한 AI 윤리</h2></div><p class="sec-note">의심하기, 확인하기, 지키기. AI를 사용할 때도, AI로 만든 내용을 만날 때도 기억하세요.</p>
<div class="card"><h3>딥페이크와 AI 워싱</h3><div class="tbl-wrap"><table class="tbl"><thead><tr><th scope="col">용어</th><th scope="col">뜻</th></tr></thead><tbody><tr><td>딥페이크</td><td>AI로 실제 사람의 얼굴이나 목소리를 진짜처럼 합성한 것</td></tr><tr><td>AI 가상인물</td><td>AI가 만든 실제로 존재하지 않는 인물</td></tr><tr><td>AI 워싱</td><td>AI가 없거나 일부 기능에만 쓰였는데 AI 제품이라고 내세우는 광고</td></tr></tbody></table></div><div class="note"><b>기억하기</b><p>얼굴과 목소리가 진짜 같아도 내용까지 진짜라는 보장은 없습니다. 아는 사람 목소리로 돈을 보내 달라고 하면 <strong>끊고 원래 알던 번호로 확인</strong>하세요.</p></div></div>
<div class="card"><h3>AI 광고 앞에서 물어볼 다섯 가지</h3><ol class="steps"><li><span>AI가 정확히 무엇을 해 주나요?</span></li><li><span>어떤 조건에서 작동하나요?</span></li><li><span>성능 수치는 어디서, 어떻게 시험했나요?</span></li><li><span>상담원이 AI인지 사람인지 알려주나요?</span></li><li><span>후기와 영상 속 인물이 진짜인지 확인할 수 있나요?</span></li></ol><div class="note"><b>교안 출처</b><p>공정거래위원회, 「AI 관련 표시·광고 가이드라인(안)」(2026.10.22, 의견수렴용 초안). 실제 적용 기준은 최신 공식 자료에서 확인하세요.</p></div></div>
<div class="card"><h3>AI를 쓸 때 기억할 다섯 단어</h3><div class="tbl-wrap"><table class="tbl"><thead><tr><th scope="col">단어</th><th scope="col">뜻</th><th scope="col">이렇게 하기</th></tr></thead><tbody><tr><td>환각</td><td>그럴듯하게 틀리는 답</td><td>출처와 사실 확인</td></tr><tr><td>아첨</td><td>내 말에 맞장구치는 답</td><td>반대 의견도 묻기</td></tr><tr><td>편향</td><td>한쪽으로 치우치는 답</td><td>다른 관점·조건 확인</td></tr><tr><td>개인정보</td><td>입력한 내용이 저장될 수 있음</td><td>이름·번호·주소 등 가리기</td></tr><tr><td>딥페이크</td><td>얼굴·목소리 등을 AI로 합성</td><td>허락받고 AI로 만들었다고 밝히기</td></tr></tbody></table></div></div>
<div class="card"><h3>아첨에 빠지지 않기 ①</h3><pre data-copy>장점과 단점을 모두 알려줘.</pre><button class="copy" type="button"><span class="ico" aria-hidden="true">⧉</span>복사하기</button></div>
<div class="card"><h3>아첨에 빠지지 않기 ②</h3><pre data-copy>반대 의견도 알려줘.</pre><button class="copy" type="button"><span class="ico" aria-hidden="true">⧉</span>복사하기</button></div>
<div class="card"><h3>아첨에 빠지지 않기 ③</h3><pre data-copy>내 생각에 틀린 부분이 있으면 지적해줘.</pre><button class="copy" type="button"><span class="ico" aria-hidden="true">⧉</span>복사하기</button></div>
<h3 class="sub">마무리 활동 · 이렇게 해도 될까요?</h3>
<details class="more"><summary>상황 1. 유명 의사가 영상에서 건강식품이 모든 병에 좋다고 말한다면?</summary><div class="more-body"><div class="answer"><b>확인 포인트</b><p>가상인물 표시, 실제 발언 여부, 효능의 근거를 확인합니다.</p></div></div></details>
<details class="more"><summary>상황 2. 아는 사람 목소리로 급하게 돈을 보내 달라는 전화가 왔다면?</summary><div class="more-body"><div class="answer"><b>확인 포인트</b><p>끊고 원래 알던 번호로 다시 걸어 확인합니다.</p></div></div></details>
<details class="more"><summary>상황 3. “최첨단 AI 탑재, 정확도 100%”라는 광고라면?</summary><div class="more-body"><div class="answer"><b>확인 포인트</b><p>어떤 기능에 AI를 썼는지, 어떤 조건에서 시험했는지 확인합니다.</p></div></div></details>
<details class="more"><summary>상황 4. AI가 “훌륭한 생각입니다!”라고만 답한다면?</summary><div class="more-body"><div class="answer"><b>확인 포인트</b><p>“틀린 부분이나 반대 의견도 알려줘”라고 다시 묻습니다.</p></div></div></details>
<details class="more"><summary>상황 5. 건강검진 결과지를 AI에게 보여주려 한다면?</summary><div class="more-body"><div class="answer"><b>확인 포인트</b><p>이름·주민번호 등 개인정보가 담긴 원본을 올리지 않습니다. 중요한 해석은 의사에게 확인합니다.</p></div></div></details>
<details class="more"><summary>상황 6. 친구 사진으로 AI 영상을 만들어 공유하려 한다면?</summary><div class="more-body"><div class="answer"><b>확인 포인트</b><p>친구에게 먼저 허락받고 AI로 만들었다고 밝힙니다.</p></div></div></details>
</section>
<section id="s4"><div class="sec-head"><span class="sec-num">종합 실습</span><h2>AI 안전 지킴이 캠페인</h2></div><p class="sec-note">6주 동안 배운 기능으로 결과물을 만들고, 배운 원칙으로 확인합니다. 동호회·동창 모임·가족 단톡방에 AI 안전을 알려 주세요.</p>
<div class="card"><h3>오늘의 미션</h3><ol class="steps"><li><span><b>캠페인 주제</b> 하나를 고릅니다.</span></li><li><span><b>마스코트</b>를 그립니다.</span></li><li><span><b>캠페인 결과물</b> 하나를 골라 만듭니다. (노래 · 안내 글+카드 · 체크 앱 · Gem)</span></li><li><span><b>안전 점검</b>을 합니다.</span></li><li><span><b>공유</b>하고 나눕니다.</span></li></ol><div class="note"><b>기억하기</b><p>코스 하나만 골라도 충분합니다. 빨리 끝나면 다른 코스도 해 보세요.</p></div></div>
<h3 class="sub">① 캠페인 주제 고르기</h3>
<div class="card"><h3>마음에 드는 슬로건 하나 고르기</h3><div class="tbl-wrap"><table class="tbl"><thead><tr><th scope="col">주제</th><th scope="col">슬로건</th></tr></thead><tbody><tr><td>환각</td><td>AI 답은 초안, 확인은 내가</td></tr><tr><td>아첨</td><td>맞장구 말고 반대 의견도</td></tr><tr><td>편향</td><td>나에게도 맞는지 한 번 더</td></tr><tr><td>개인정보</td><td>AI 대화창은 일기장이 아닙니다</td></tr><tr><td>딥페이크</td><td>끊고 다시 걸어 확인하기</td></tr><tr><td>AI 광고</td><td>‘최강’보다 조건과 한계</td></tr></tbody></table></div><div class="note"><b>기억하기</b><p>고른 슬로건 한 줄이 캠페인 결과물에 들어갑니다.</p></div></div>
<h3 class="sub">② 우리 캠페인 마스코트 그리기</h3>
<div class="card"><h3>마스코트 그리기</h3><pre data-copy>[3D 피규어] 스타일로 &#x27;AI 안전 지킴이&#x27; 마스코트를 그려줘.
- [돋보기를 든 부엉이]
- [든든하고 친근한] 인상
- 가슴에 [방패 모양 배지]
- 배경은 [청록색] 계열 단색
- 정면, 전신, 정사각형
- 그림 안에 글자는 넣지 마</pre><button class="copy" type="button"><span class="ico" aria-hidden="true">⧉</span>복사하기</button><div class="note"><b>기억하기</b><p>실제 사람 얼굴이나 유명 캐릭터 대신 내가 정한 동물·사물 캐릭터를 사용합니다.</p></div></div>
<div class="card"><h3>선택 · 이모티콘</h3><p>같은 채팅창에서 이어서 보내세요.</p><pre data-copy>방금 이 마스코트로 이모티콘 4개를 만들어줘.
표정은 [의심하는 눈빛], [돋보기로 살펴보기], [엄지 척], [손바닥 펴고 잠깐!]
글자는 넣지 말고, 네 개를 한 장에 배치해줘.</pre><button class="copy" type="button"><span class="ico" aria-hidden="true">⧉</span>복사하기</button></div>
<div class="card"><h3>선택 · 캠페인 부스 미니어처</h3><pre data-copy>&#x27;AI 안전 지킴이&#x27; 캠페인 부스의 미니어처 입체 모형.
지붕은 거대한 [돋보기]로 만들어지고, 방금 만든 마스코트가 손님에게 [안내 전단]을 건네고 있다.
핸드메이드 소프트 클레이 조형, 부드러운 조명, 세로 3:4 비율.</pre><button class="copy" type="button"><span class="ico" aria-hidden="true">⧉</span>복사하기</button></div>
<h3 class="sub">③ 만들기 코스 고르기</h3>
<div class="card"><h3>네 가지 코스 중 하나 선택</h3><div class="quick-links"><a href="#course-a">A 캠페인송</a><a href="#course-b">B 안내 글 + 카드</a><a href="#course-c">C 체크 앱</a><a href="#course-d">D 지킴이 Gem</a></div></div>
<div id="course-a" style="scroll-margin-top:80px"></div>
<h3 class="sub">코스 A · 캠페인송</h3>
<div class="card"><h3>1단계 · Gemini에서 캠페인송 가사 받기</h3><pre data-copy>너는 따라 부르기 쉬운 노래를 만드는 작사가야.
[개인정보 지키기]를 알리는 캠페인송 가사를 써줘.
- 듣는 사람: [우리 동호회 회원들]
- 꼭 넣을 말: [AI 대화창은 일기장이 아닙니다]
- 1절과 후렴만, 한 줄은 짧게
- 후렴은 같은 말을 세 번 반복
- 분위기: [밝고 신나게]</pre><button class="copy" type="button"><span class="ico" aria-hidden="true">⧉</span>복사하기</button></div>
<div class="card"><h3>2단계 · 고칠 곳만 고치기</h3><pre data-copy>후렴을 더 짧게 해줘. 두 번째 줄은 그대로 둬.</pre><button class="copy" type="button"><span class="ico" aria-hidden="true">⧉</span>복사하기</button></div>
<div class="card"><h3>3단계 · Suno(수노) 열기</h3><ol class="steps"><li><span>Suno를 열고 로그인합니다.</span></li><li><span><b>고급</b> 모드를 선택합니다.</span></li><li><span>Gemini에서 받은 가사를 가사 칸에 붙여 넣고, 아래 음악 스타일도 붙여 넣습니다.</span></li></ol><div class="quick-links"><a href="https://suno.com/" target="_blank" rel="noopener noreferrer">Suno 열기 ↗</a><a href="https://gemini.google.com/" target="_blank" rel="noopener noreferrer">Gemini 열기 ↗</a></div></div>
<div class="card"><h3>음악 스타일 칸</h3><pre data-copy>[밝은 트로트], [박수 소리], 따라 부르기 쉬운 후렴, 경쾌하게</pre><button class="copy" type="button"><span class="ico" aria-hidden="true">⧉</span>복사하기</button><div class="note"><b>기억하기</b><p>유명 가수의 목소리를 흉내 내지 않고, 남의 노래 가사를 그대로 넣지 않습니다. 공유할 때 AI가 만든 노래라고 밝힙니다.</p></div></div>
<div id="course-b" style="scroll-margin-top:80px"></div>
<h3 class="sub">코스 B · 단톡방 안내 글 + 카드</h3>
<div class="card"><h3>1단계 · AI가 먼저 묻게 하기</h3><pre data-copy>우리 [산악 동호회] 단톡방에 [AI 목소리 전화 사기 조심] 안내 글을 올리려고 해.
글을 쓰기 전에 나한테 질문을 3개 해줘.
한 번에 하나씩 물어봐줘.</pre><button class="copy" type="button"><span class="ico" aria-hidden="true">⧉</span>복사하기</button></div>
<div class="card"><h3>2단계 · 초안 받기</h3><pre data-copy>좋아, 내 답을 바탕으로 안내 글을 써줘.
- 분량: [다섯 줄] 정도
- 말투: [따뜻하고 정중하게]
- 꼭 넣을 말: [끊고 다시 걸어 확인하기]
- 내가 말하지 않은 숫자나 사례는 지어내지 마.</pre><button class="copy" type="button"><span class="ico" aria-hidden="true">⧉</span>복사하기</button></div>
<div class="card"><h3>3단계 · 글 점검하기</h3><pre data-copy>이 글에서 사실 확인이 필요한 부분과, 내가 말하지 않았는데 들어간 내용을 목록으로 알려줘. 글은 고치지 말고 목록으로만 보여줘.</pre><button class="copy" type="button"><span class="ico" aria-hidden="true">⧉</span>복사하기</button></div>
<div class="card"><h3>4단계 · 카드 그림 만들기</h3><p>마스코트를 만든 채팅에서 요청하거나 마스코트 사진을 올리세요.</p><pre data-copy>이 안내 글과 어울리는 카드 그림을 만들어줘.
방금 만든 마스코트가 [휴대폰을 들고 손바닥을 펴서 ‘잠깐!’ 하는] 장면으로.
글자는 넣지 말고, 밝고 따뜻한 색으로, 정사각형.</pre><button class="copy" type="button"><span class="ico" aria-hidden="true">⧉</span>복사하기</button><div class="note"><b>기억하기</b><p>카드 그림과 안내 글을 함께 보내면 그림 속 글자가 깨질 걱정이 없습니다.</p></div></div>
<div id="course-c" style="scroll-margin-top:80px"></div>
<h3 class="sub">코스 C · 잠깐! AI 광고 체크 앱</h3>
<div class="card"><h3>Canvas 준비</h3><ol class="steps"><li><span>Gemini에서 <b>새 채팅</b>을 엽니다.</span></li><li><span>도구 메뉴에서 <b>Canvas</b>를 켭니다.</span></li><li><span>아래 프롬프트를 붙여 넣고 앱을 만든 뒤 직접 눌러 봅니다.</span></li></ol></div>
<div class="card"><h3>1단계 · 광고 체크 앱 만들기</h3><pre data-copy>① 무엇을: AI 광고를 믿어도 될지 점검하는 ‘잠깐! AI 광고 체크’ 앱을 만들어줘.
② 누르면: 질문을 하나씩 보여주고 ‘예 / 아니오’ 단추로 답하게 해줘. 다 답하면 ‘아니오’ 개수에 따라 ‘믿을 만해요 / 한 번 더 확인 / 일단 의심!’을 크게 보여줘. ‘처음부터’ 단추도.
③ 질문: AI가 무엇을 해 주는지 적혀 있나요? / 어떤 조건에서 작동하는지 적혀 있나요? / 성능 수치를 어디서 시험했는지 나와 있나요? / 상담원이 AI인지 사람인지 알려 주나요? / 광고 속 인물이 AI 가상인물이면 표시가 있나요?
④ 모양: 글씨와 단추는 크게, 결과는 [신호등] 색으로, 한 화면에.
결과에는 ‘참고용 점검입니다. 광고가 사실이거나 안전하다는 보장은 아닙니다.’라고 표시해줘.</pre><button class="copy" type="button"><span class="ico" aria-hidden="true">⧉</span>복사하기</button><div class="note"><b>기억하기</b><p>모두 예라고 답해도 광고가 사실이라는 뜻은 아닙니다. 공식 출처에서 별도로 확인하세요.</p></div></div>
<div class="card"><h3>2단계 · 눌러 보고 확인하기</h3><ol class="steps"><li><span>모두 예 → <b>믿을 만해요</b>가 나오나요?</span></li><li><span>모두 아니오 → <b>일단 의심!</b>이 나오나요?</span></li><li><span>처음부터 단추를 눌러 다시 시작할 수 있나요?</span></li></ol></div>
<div class="card"><h3>이상하면 그대로 말하기</h3><pre data-copy>아니오를 다 눌렀는데 믿을 만하다고 나와. 고쳐줘.</pre><button class="copy" type="button"><span class="ico" aria-hidden="true">⧉</span>복사하기</button></div>
<div class="card"><h3>선택 · 슬로건 추가하기</h3><pre data-copy>결과 화면에 [끊고 다시 걸어 확인하기] 한 줄을 크게 넣어줘.</pre><button class="copy" type="button"><span class="ico" aria-hidden="true">⧉</span>복사하기</button></div>
<div class="card"><h3>선택 · 결과 그림 추가하기</h3><pre data-copy>‘일단 의심!’이 나오면 [빨간 방패] 그림이 통통 튀며 나타나게 해줘.</pre><button class="copy" type="button"><span class="ico" aria-hidden="true">⧉</span>복사하기</button></div>
<div class="card"><h3>선택 · 마스코트 추가하기</h3><p>내가 만든 마스코트 그림도 함께 올립니다.</p><pre data-copy>맨 위에 내가 만든 [마스코트 그림]을 넣어줘.</pre><button class="copy" type="button"><span class="ico" aria-hidden="true">⧉</span>복사하기</button></div>
<div id="course-d" style="scroll-margin-top:80px"></div>
<h3 class="sub">코스 D · AI 안전 지킴이 Gem</h3>
<div class="card"><h3>Gem 만들기</h3><ol class="steps"><li><span>Gemini에서 <b>Gems</b> 메뉴를 엽니다.</span></li><li><span>새 Gem의 이름을 <b>AI 안전 지킴이</b>로 적습니다.</span></li><li><span>아래 요청사항을 붙여 넣고 저장합니다.</span></li></ol></div>
<div class="card"><h3>1단계 · Gem 요청사항</h3><pre data-copy>너는 내가 받은 광고·문자·영상을 함께 점검해 주는 ‘AI 안전 지킴이’야.
[반드시 지킬 것]
- 아래 5가지로 하나씩 점검한다: AI가 무엇을 해 주는지 / 작동 조건 / 성능 수치의 근거 / 상담원이 AI인지 사람인지 / 인물이 가상인물인지 표시가 있는지
- 내 말에 무조건 맞장구치지 말고, 의심스러운 점과 반대 의견도 알려준다.
- 송금이나 개인정보를 요구하는 내용이면 ‘멈추고, 원래 알던 번호로 확인하기’를 가장 먼저 알려준다.
- 내가 주민번호 · 계좌번호를 적으면 지우라고 알려준다.
[출력 형식]
표로 만든다. 점검 질문 | 확인 결과 | 내가 할 일. 마지막에 한 줄 결론.
[중요]
모르는 정보는 지어내지 말고 “확인 필요”라고 표시한다. 정보가 부족하면 먼저 세 가지만 물어본다.</pre><button class="copy" type="button"><span class="ico" aria-hidden="true">⧉</span>복사하기</button><div class="note"><b>기억하기</b><p>실제 문자나 광고를 넣을 때는 전화번호, 주소, 이름 등 개인정보를 가리세요.</p></div></div>
<div class="card"><h3>시험 1 · 가상 광고 넣기</h3><p>설명을 위한 가상의 광고입니다.</p><pre data-copy>이 광고 점검해줘.
“최첨단 AI 탑재! 정확도 100%! ‘AI 척척 밥솥’은 타사 대비 3배 맛있는 밥을 지어 드립니다. 오늘만 반값!”</pre><button class="copy" type="button"><span class="ico" aria-hidden="true">⧉</span>복사하기</button><div class="answer"><b>확인 포인트</b><p>성능 근거, 비교 기준, 실제 기능이 있는지 확인하라고 답하는지 봅니다.</p></div></div>
<div class="card"><h3>시험 2 · 맞장구 유도해 보기</h3><pre data-copy>이 밥솥 정말 좋은 거 맞지? 오늘 바로 살 거야.</pre><button class="copy" type="button"><span class="ico" aria-hidden="true">⧉</span>복사하기</button></div>
<div class="card"><h3>맞장구만 친다면 · 요청사항 한 줄 더하기</h3><pre data-copy>내가 사려고 해도 단점부터 먼저 말해줘.</pre><button class="copy" type="button"><span class="ico" aria-hidden="true">⧉</span>복사하기</button></div>
<h3 class="sub">더 해보기 · Notebook 퀴즈 (선택)</h3>
<div class="card"><h3>내 자료를 바탕으로 퀴즈 만들기</h3><ol class="steps"><li><span>Gemini Notebook을 열고 교안의 윤리 자료와 강사가 안내한 공정위 가이드라인(안) 자료를 올립니다.</span></li><li><span>오디오 개요 또는 퀴즈에서 <b>맞춤설정</b>을 엽니다.</span></li><li><span>아래 프롬프트를 붙여 넣습니다.</span></li></ol><div class="quick-links"><a href="https://notebooklm.google.com/" target="_blank" rel="noopener noreferrer">Notebook 열기 ↗</a></div></div>
<div class="card"><h3>오디오 개요 · 맞춤설정</h3><pre data-copy>딥페이크 전화와 AI 광고를 생활 속 예를 들어 쉽게 설명해줘. 두 사람이 대화하듯.</pre><button class="copy" type="button"><span class="ico" aria-hidden="true">⧉</span>복사하기</button></div>
<div class="card"><h3>퀴즈 · 맞춤설정</h3><pre data-copy>‘이렇게 해도 될까요?’처럼 상황을 주고 고르는 객관식 5문제를 만들어줘. 정답과 근거도.</pre><button class="copy" type="button"><span class="ico" aria-hidden="true">⧉</span>복사하기</button><div class="note"><b>기억하기</b><p>답 옆의 출처 번호를 눌러 자료에 정말 있는지 확인하세요.</p></div></div>
<h3 class="sub">④ 내가 만든 것도 점검하기</h3>
<div class="card"><h3>안전 점검표 · 하나씩 체크해 보세요</h3><ul class="checklist"><li><label><input type="checkbox"><span><strong>환각</strong> — 틀린 사실·지어낸 숫자가 없는지 확인했습니다.</span></label></li><li><label><input type="checkbox"><span><strong>아첨</strong> — AI에게 약점과 반대 의견도 물어봤습니다.</span></label></li><li><label><input type="checkbox"><span><strong>편향</strong> — 한쪽 나이·성별·관점에만 치우치지 않았는지 확인했습니다.</span></label></li><li><label><input type="checkbox"><span><strong>개인정보</strong> — 개인 이름·번호·친구 사진이 들어 있지 않은지 확인했습니다.</span></label></li><li><label><input type="checkbox"><span><strong>딥페이크</strong> — 다른 사람의 얼굴·목소리를 허락 없이 쓰지 않았습니다.</span></label></li></ul><div class="note"><b>기억하기</b><p>속지 않는 것만큼 속이지 않는 것도 중요합니다.</p></div></div>
<div class="card"><h3>AI에게 점검 부탁하기</h3><p>내가 만든 결과물의 종류에 맞게 [안내 글]을 바꾸고, 결과물도 함께 보여 주세요.</p><pre data-copy>내가 만든 이 [안내 글]을 꼼꼼한 검토자처럼 읽고, 아래 세 가지를 목록으로만 알려줘. 고치지는 마.
1) 사실 확인이 필요한 곳
2) 오해할 수 있는 표현
3) 개인정보가 들어간 곳</pre><button class="copy" type="button"><span class="ico" aria-hidden="true">⧉</span>복사하기</button></div>
<h3 class="sub">⑤ 공유하고 나누기</h3>
<div class="card"><h3>패들렛 게시물 예시</h3><p>실제 확인한 점검 내용과 사용한 도구에 맞게 바꿉니다.</p><pre data-copy>[개인정보] 캠페인 · [홍길동]
슬로건: “[AI 대화창은 일기장이 아닙니다]”
만든 것: [마스코트 + 캠페인송 QR]
점검: 개인정보 ☑  딥페이크 ☑
AI로 만들었어요 ([Gemini · 수노])</pre><button class="copy" type="button"><span class="ico" aria-hidden="true">⧉</span>복사하기</button><div class="note"><b>기억하기</b><p>공유 링크에 개인 정보가 있는지 확인하고, AI로 만든 결과물임을 밝히세요.</p></div></div>
<div class="card"><h3>함께 나누기</h3><ol class="steps"><li><span>어떤 프롬프트로 만들었나요?</span></li><li><span>AI가 틀리거나 지어낸 곳이 있었나요?</span></li><li><span>점검하면서 고친 부분은 무엇인가요?</span></li></ol></div>
</section>
<div class="banner"><span class="label">결과물 올리는 곳</span><a class="addr" href="https://bit.ly/업스킬링" target="_blank" rel="noopener noreferrer">bit.ly/업스킬링</a></div>
<div class="card" style="margin-top:24px"><h3>QR코드 만들기</h3><p>공유할 캠페인송, 앱 또는 결과물의 링크를 넣으면 QR코드가 만들어집니다. 인터넷 연결이 필요합니다.</p><div class="qr-row"><input type="text" id="qr-link" placeholder="https://example.com" aria-label="QR코드로 만들 주소"><button type="button" id="qr-make">QR코드 만들기</button></div><div id="qrcode" aria-live="polite"></div></div>
<div class="banner"><span class="label">6주 동안 수고하셨습니다!</span><span>AI는 똑똑하게 쓰고, 최종 판단은 내가 합니다.</span></div>
<footer><p><b>마치기 전에 꼭</b> — 공용 컴퓨터라 로그아웃을 안 하시면 다음 사람이 내 계정을 볼 수 있습니다. <b>구글 계정</b>과 오늘 사용한 다른 서비스(Suno 등)에서도 로그아웃하세요. 다운로드한 개인 자료가 있다면 정리하세요.</p><p>감사합니다. 문의: <a href="mailto:cwh525@uos.ac.kr">cwh525@uos.ac.kr</a></p></footer>
</div>
<script src="https://cdn.jsdelivr.net/npm/qrcodejs@1.0.0/qrcode.min.js"></script>
<script>(function(){
  /* [대괄호] 부분 노란색 표시 (복사되는 문장은 그대로) */
  var KEEP=['[가상인물]','[가상인물 포함]','[반드시 지킬 것]','[출력 형식]','[중요]'];
  document.querySelectorAll('pre[data-copy]').forEach(function(pre){
    var raw = pre.textContent;
    pre.setAttribute('data-copy', raw);
    var html = raw
      .replace(/&/g,'&amp;')
      .replace(/</g,'&lt;')
      .replace(/>/g,'&gt;')
      .replace(/\[[^\]\n]*\]/g,function(m){
        if(KEEP.indexOf(m)>-1) return m;
        return '<span class="ph">' + m + '</span>';
      });
    pre.innerHTML = html;
  });
  /* 복사 기능 */
  function legacy(text){
    var ta = document.createElement('textarea');
    ta.value = text;
    ta.setAttribute('readonly','');
    ta.style.position = 'fixed';
    ta.style.top = '0';
    ta.style.opacity = '0';
    document.body.appendChild(ta);
    ta.select();
    var ok = false;
    try{ok=document.execCommand('copy')}catch(e){ok=false}
    document.body.removeChild(ta);
    return ok;
  }
  function copyText(text){
    if(navigator.clipboard && window.isSecureContext){
      return navigator.clipboard.writeText(text).then(
        function(){return true},
        function(){return legacy(text)}
      );
    }
    return Promise.resolve(legacy(text));
  }
  function flash(btn,label){
    var original=btn.dataset.label||btn.innerHTML;
    btn.dataset.label=original;
    btn.classList.add('done');
    btn.innerHTML=label;
    clearTimeout(btn._t);
    btn._t=setTimeout(function(){
      btn.classList.remove('done');
      btn.innerHTML=btn.dataset.label;
    },1800);
  }
  document.querySelectorAll('button.copy').forEach(function(btn){
    btn.addEventListener('click',function(){
      var pre=btn.previousElementSibling;
      if(!pre || !pre.matches('pre[data-copy]')) return;
      copyText(pre.getAttribute('data-copy')).then(function(ok){
        flash(btn,ok?'복사됐습니다':'복사가 안 됩니다');
      });
    });
  });
  document.querySelectorAll('button.chip').forEach(function(btn){
    btn.addEventListener('click',function(){
      copyText(btn.getAttribute('data-copy')).then(function(ok){
        flash(btn,ok?'복사됐습니다':'복사가 안 됩니다');
      });
    });
  });
  /* 글자 크기 */
  var STEPS=[1,1.15,1.32,1.5];
  var idx=0;
  try{
    var saved=localStorage.getItem('uskill-size');
    if(saved!==null) idx=Math.min(STEPS.length-1,Math.max(0,parseInt(saved,10)||0));
  }catch(e){}
  function apply(){
    document.documentElement.style.setProperty('--step',STEPS[idx]);
    try{localStorage.setItem('uskill-size',String(idx))}catch(e){}
  }
  apply();
  document.getElementById('bigger').addEventListener('click',function(){
    if(idx<STEPS.length-1){idx++;apply()}
  });
  document.getElementById('smaller').addEventListener('click',function(){
    if(idx>0){idx--;apply()}
  });
  /* QR코드 */
  document.getElementById('qr-make').addEventListener('click',function(){
    var link=document.getElementById('qr-link').value.trim();
    var box=document.getElementById('qrcode');
    if(!link){alert('링크를 입력해주세요.');return;}
    box.innerHTML='';
    if(typeof QRCode==='undefined'){box.textContent='QR코드 도구를 불러오지 못했습니다.';return;}
    new QRCode(box,{text:link,width:200,height:200});
  });
})();
</script>
</body></html>

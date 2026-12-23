[index.html](https://github.com/user-attachments/files/36737340/index.html)
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Afterword</title>
<link rel="icon" type="image/svg+xml" href="icon.svg">
<link rel="apple-touch-icon" href="icon-180.png">
<link rel="manifest" href="manifest.webmanifest">
<meta name="theme-color" content="#3f6b5a">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-title" content="Afterword">
<style>
  :root { --bg:#f7f5f0; --card:#fff; --ink:#2b2a28; --muted:#8a8680; --accent:#3f6b5a; --line:#e6e2d9; --star:#e5a823; --danger:#b3392f; }
  * { box-sizing:border-box; }
  body { margin:0; font-family:-apple-system,"Apple SD Gothic Neo","Noto Sans KR",sans-serif; background:var(--bg); color:var(--ink); }
  header { display:flex; align-items:center; gap:12px; flex-wrap:wrap; padding:14px 20px; background:var(--card); border-bottom:1px solid var(--line); position:sticky; top:0; z-index:5; }
  header h1 { font-size:18px; margin:0 12px 0 0; }
  .tab { border:0; background:none; padding:6px 12px; border-radius:16px; cursor:pointer; font-size:14px; color:var(--muted); }
  .tab.active { background:var(--accent); color:#fff; }
  .spacer { flex:1; }
  button.btn { border:1px solid var(--line); background:var(--card); padding:7px 12px; border-radius:8px; cursor:pointer; font-size:13px; color:var(--ink); }
  button.btn.primary { background:var(--accent); border-color:var(--accent); color:#fff; }
  button.btn.danger { color:var(--danger); }
  main { max-width:960px; margin:0 auto; padding:20px; }
  .toolbar { display:flex; gap:8px; flex-wrap:wrap; margin-bottom:16px; }
  input, select, textarea { font:inherit; padding:8px 10px; border:1px solid var(--line); border-radius:8px; background:#fff; width:100%; }
  .toolbar input { flex:1; min-width:160px; width:auto; } .toolbar select { width:auto; }
  .grid { display:grid; grid-template-columns:repeat(auto-fill,minmax(150px,1fr)); gap:16px; }
  .book { background:var(--card); border:1px solid var(--line); border-radius:10px; overflow:hidden; cursor:pointer; }
  .book:hover { box-shadow:0 2px 10px rgba(0,0,0,.08); }
  .cover { aspect-ratio:2/3; background:#e9e5da; display:flex; align-items:center; justify-content:center; color:var(--muted); font-size:13px; padding:8px; text-align:center; }
  .cover img { width:100%; height:100%; object-fit:cover; }
  .cover:has(img) { padding:0; }
  .meta { padding:8px 10px; } .meta .t { font-size:14px; font-weight:600; overflow:hidden; text-overflow:ellipsis; white-space:nowrap; }
  .meta .a { font-size:12px; color:var(--muted); overflow:hidden; text-overflow:ellipsis; white-space:nowrap; }
  .badge { display:inline-block; font-size:11px; padding:2px 7px; border-radius:10px; background:#eee9dc; margin-top:4px; }
  .badge.reading { background:#dbe9e2; } .badge.done { background:var(--accent); color:#fff; }
  .stars { color:var(--star); letter-spacing:1px; font-size:13px; }
  .empty { text-align:center; color:var(--muted); padding:60px 0; }
  .overlay { position:fixed; inset:0; background:rgba(0,0,0,.4); display:flex; align-items:flex-start; justify-content:center; overflow:auto; padding:30px 12px; z-index:10; }
  .modal { background:var(--card); border-radius:12px; width:100%; max-width:560px; padding:20px; }
  .modal h2 { margin:0 0 14px; font-size:17px; }
  label { display:block; font-size:12px; color:var(--muted); margin:10px 0 4px; }
  .row { display:flex; gap:10px; } .row > * { flex:1; }
  .actions { display:flex; gap:8px; margin-top:18px; }
  .results { max-height:220px; overflow:auto; margin-top:8px; border:1px solid var(--line); border-radius:8px; }
  .result { display:flex; gap:10px; padding:8px; cursor:pointer; border-bottom:1px solid var(--line); } .result:last-child { border:0; }
  .result:hover { background:#f3f0e8; } .result img { width:36px; height:52px; object-fit:cover; background:#e9e5da; }
  .result .a { font-size:12px; color:var(--muted); }
  .star-input span { font-size:26px; cursor:pointer; color:#d8d3c6; } .star-input span.on { color:var(--star); }
  .note { border-left:3px solid var(--accent); background:#f7f5f0; padding:6px 10px; margin:6px 0; font-size:14px; display:flex; gap:8px; }
  .note .x { margin-left:auto; cursor:pointer; color:var(--muted); }
  .stats { display:grid; grid-template-columns:repeat(auto-fit,minmax(130px,1fr)); gap:12px; margin-bottom:20px; }
  .stat { background:var(--card); border:1px solid var(--line); border-radius:10px; padding:14px; }
  .stat b { display:block; font-size:24px; } .stat span { font-size:12px; color:var(--muted); }
  .panel { background:var(--card); border:1px solid var(--line); border-radius:10px; padding:16px; margin-bottom:16px; }
  .panel h3 { margin:0 0 12px; font-size:14px; }
  .bars { display:flex; align-items:flex-end; gap:6px; height:140px; }
  .bar { flex:1; display:flex; flex-direction:column; align-items:center; justify-content:flex-end; height:100%; font-size:11px; color:var(--muted); }
  .bar { cursor:pointer; border-radius:6px; } .bar:hover { background:#f3f0e8; } .bar.sel { background:#e3ede8; color:var(--ink); font-weight:600; }
  .mbook { display:flex; align-items:center; gap:10px; padding:8px 4px; border-bottom:1px solid var(--line); cursor:pointer; } .mbook:last-child { border:0; }
  .mbook:hover { background:#f3f0e8; } .mbook .cv { width:32px; height:46px; flex:none; background:#e9e5da; border-radius:3px; overflow:hidden; } .mbook .cv img { width:100%; height:100%; object-fit:cover; }
  .mbook .d { margin-left:auto; font-size:12px; color:var(--muted); }
  .bar i { display:block; width:100%; background:var(--accent); border-radius:4px 4px 0 0; min-height:0; }
  .progress { height:12px; background:#ece8dd; border-radius:6px; overflow:hidden; margin:8px 0; } .progress i { display:block; height:100%; background:var(--accent); }
  .cover-edit { display:flex; gap:12px; align-items:center; }
  .cover-edit .cover { width:72px; flex:none; border-radius:6px; overflow:hidden; font-size:11px; }
  .cover-edit .btns { display:flex; gap:6px; flex-wrap:wrap; }
  .err { color:var(--danger); font-size:13px; margin-top:6px; }
</style>
</head>
<body>
<header>
  <h1>Afterword</h1>
  <button class="tab active" data-tab="library">내 서재</button>
  <button class="tab" data-tab="stats">통계</button>
  <span class="spacer"></span>
  <button class="btn" id="exportBtn">내보내기</button>
  <button class="btn" id="importBtn">가져오기</button>
  <input type="file" id="importFile" accept="application/json" hidden>
  <button class="btn primary" id="addBtn">+ 책 추가</button>
</header>
<main id="main"></main>
<div id="modalRoot"></div>

<script>
// ---------- 저장 계층 (localStorage 접근은 이 블록에서만) ----------
const BOOKS_KEY = 'reading-log:v1';
const GOAL_KEY = 'reading-log:goal';
function loadBooks() {
  try { const v = JSON.parse(localStorage.getItem(BOOKS_KEY)); return Array.isArray(v) ? v : []; }
  catch { return []; }
}
function saveBooks() { localStorage.setItem(BOOKS_KEY, JSON.stringify(state.books)); } // 저장 공간 초과 시 예외를 던짐
function loadGoal() { return Number(localStorage.getItem(GOAL_KEY)) || 0; }
function saveGoal(n) { localStorage.setItem(GOAL_KEY, String(n)); }

// ---------- 상태 ----------
const state = { books: loadBooks(), tab: 'library', filter: 'all', query: '', goal: loadGoal(), statMonth: null };
const STATUS = { want: '읽고 싶은', reading: '읽는 중', done: '완독' };
const uid = () => Date.now().toString(36) + Math.random().toString(36).slice(2, 7);
const today = () => new Date().toISOString().slice(0, 10);
const stars = n => '★'.repeat(n) + '☆'.repeat(5 - n);

// DOM 헬퍼: 모든 문자열은 textContent/속성으로만 삽입 (외부 API 응답 XSS 방지)
function h(tag, props = {}, ...kids) {
  const el = document.createElement(tag);
  for (const [k, v] of Object.entries(props)) {
    if (k === 'class') el.className = v;
    else if (k.startsWith('on')) el.addEventListener(k.slice(2), v);
    else if (v !== false && v != null) el.setAttribute(k, v);
  }
  for (const kid of kids.flat()) if (kid != null) el.append(kid.nodeType ? kid : document.createTextNode(kid));
  return el;
}

// ---------- 렌더링 ----------
function render() {
  document.querySelectorAll('.tab').forEach(t => t.classList.toggle('active', t.dataset.tab === state.tab));
  const main = document.getElementById('main');
  main.replaceChildren(state.tab === 'library' ? renderLibrary() : renderStats());
}

function coverEl(b) {
  return h('div', { class: 'cover' }, b.cover ? h('img', { src: b.cover, alt: '', loading: 'lazy' }) : b.title);
}

function renderLibrary() {
  const q = state.query.trim().toLowerCase();
  const list = state.books
    .filter(b => state.filter === 'all' || b.status === state.filter)
    .filter(b => !q || (b.title + ' ' + b.author).toLowerCase().includes(q))
    .sort((a, b) => b.addedAt - a.addedAt);

  const search = h('input', { type: 'search', placeholder: '제목·저자 검색', value: state.query });
  search.addEventListener('input', () => { state.query = search.value; refreshGrid(); });
  const sel = h('select', {}, h('option', { value: 'all' }, '전체'),
    Object.entries(STATUS).map(([k, v]) => h('option', { value: k, selected: state.filter === k ? '' : false }, v)));
  sel.addEventListener('change', () => { state.filter = sel.value; refreshGrid(); });

  const wrap = h('div', {}, h('div', { class: 'toolbar' }, search, sel), h('div', { id: 'gridHolder' }));
  wrap.querySelector('#gridHolder').append(gridFor(list));
  return wrap;
}
function refreshGrid() { // 검색 입력 포커스를 유지하기 위해 그리드만 갱신
  const q = state.query.trim().toLowerCase();
  const list = state.books.filter(b => state.filter === 'all' || b.status === state.filter)
    .filter(b => !q || (b.title + ' ' + b.author).toLowerCase().includes(q)).sort((a, b) => b.addedAt - a.addedAt);
  document.getElementById('gridHolder').replaceChildren(gridFor(list));
}
function gridFor(list) {
  if (!list.length) return h('div', { class: 'empty' }, state.books.length ? '조건에 맞는 책이 없습니다.' : '아직 등록한 책이 없습니다. "+ 책 추가"로 시작해 보세요.');
  return h('div', { class: 'grid' }, list.map(b =>
    h('div', { class: 'book', onclick: () => openBookModal(b.id) }, coverEl(b),
      h('div', { class: 'meta' }, h('div', { class: 't' }, b.title), h('div', { class: 'a' }, b.author || '저자 미상'),
        h('span', { class: 'badge ' + b.status }, STATUS[b.status]),
        b.rating ? h('div', { class: 'stars' }, stars(b.rating)) : null))));
}

function renderStats() {
  const done = state.books.filter(b => b.status === 'done');
  const year = new Date().getFullYear();
  const rated = state.books.filter(b => b.rating);
  const avg = rated.length ? (rated.reduce((s, b) => s + b.rating, 0) / rated.length).toFixed(1) : '-';
  const months = Array(12).fill(0);
  const byMonth = Array.from({ length: 12 }, () => []);
  let doneThisYear = 0;
  for (const b of done) {
    const d = b.finishedAt || '';
    if (d.startsWith(String(year))) { const m = Number(d.slice(5, 7)) - 1; months[m]++; byMonth[m].push(b); doneThisYear++; }
  }
  const max = Math.max(1, ...months);
  const stat = (n, label) => h('div', { class: 'stat' }, h('b', {}, String(n)), h('span', {}, label));

  const goalInput = h('input', { type: 'number', min: '0', value: state.goal || '', placeholder: '권', style: 'flex:0 0 90px' });
  goalInput.addEventListener('change', () => { state.goal = Math.max(0, Number(goalInput.value) || 0); saveGoal(state.goal); render(); });
  const pct = state.goal ? Math.min(100, Math.round(doneThisYear / state.goal * 100)) : 0;

  return h('div', {},
    h('div', { class: 'stats' }, stat(state.books.length, '전체 책'), stat(done.length, '완독'),
      stat(state.books.filter(b => b.status === 'reading').length, '읽는 중'), stat(avg, '평균 별점')),
    h('div', { class: 'panel' }, h('h3', {}, `${year}년 월별 완독`),
      h('div', { class: 'bars' }, months.map((n, i) =>
        h('div', { class: 'bar' + (state.statMonth === i ? ' sel' : ''), onclick: () => { state.statMonth = state.statMonth === i ? null : i; render(); } },
          n || '', h('i', { style: `height:${n / max * 100}%` }), `${i + 1}월`))),
      state.statMonth == null ? h('div', { class: 'a', style: 'font-size:12px;color:var(--muted);margin-top:10px' }, '월을 누르면 그달에 읽은 책을 볼 수 있어요.')
        : h('div', { style: 'margin-top:14px' }, h('h3', {}, `${state.statMonth + 1}월에 완독한 책 (${byMonth[state.statMonth].length}권)`),
          byMonth[state.statMonth].length ? byMonth[state.statMonth].sort((a, b) => a.finishedAt.localeCompare(b.finishedAt)).map(b =>
            h('div', { class: 'mbook', onclick: () => openBookModal(b.id) },
              h('div', { class: 'cv' }, b.cover ? h('img', { src: b.cover, alt: '' }) : null),
              h('div', {}, h('div', { style: 'font-weight:600;font-size:14px' }, b.title), h('div', { style: 'font-size:12px;color:var(--muted)' }, b.author || '저자 미상')),
              b.rating ? h('span', { class: 'stars' }, stars(b.rating)) : null,
              h('span', { class: 'd' }, b.finishedAt)))
            : h('div', { style: 'color:var(--muted);font-size:13px' }, '이 달에 완독한 책이 없습니다.'))),
    h('div', { class: 'panel' }, h('h3', {}, `${year}년 독서 목표`),
      h('div', { class: 'row', style: 'align-items:center;justify-content:flex-start' }, goalInput, h('span', {}, '권 목표')),
      h('div', { class: 'progress' }, h('i', { style: `width:${pct}%` })),
      h('div', {}, state.goal ? `${doneThisYear} / ${state.goal}권 (${pct}%)` : '목표 권수를 입력하세요.')));
}

// ---------- 모달 ----------
const modalRoot = document.getElementById('modalRoot');
function closeModal() { modalRoot.replaceChildren(); }
function openModal(content) {
  const ov = h('div', { class: 'overlay' }, h('div', { class: 'modal' }, content));
  ov.addEventListener('mousedown', e => { if (e.target === ov) closeModal(); });
  modalRoot.replaceChildren(ov);
}

// Google Books 검색 (키 불필요). 실패 시 호출부에서 수동 입력으로 폴백.
async function searchBooks(q) {
  const res = await fetch('https://www.googleapis.com/books/v1/volumes?maxResults=10&q=' + encodeURIComponent(q));
  if (!res.ok) throw new Error('HTTP ' + res.status);
  const data = await res.json();
  return (data.items || []).map(it => ({
    title: it.volumeInfo.title || '',
    author: (it.volumeInfo.authors || []).join(', '),
    cover: (it.volumeInfo.imageLinks?.thumbnail || '').replace(/^http:/, 'https:'),
  }));
}

function openBookModal(id) {
  const existing = id ? state.books.find(b => b.id === id) : null;
  const book = existing ? structuredClone(existing)
    : { id: uid(), title: '', author: '', cover: '', status: 'want', rating: 0, startedAt: '', finishedAt: '', review: '', notes: [], addedAt: Date.now() };

  const f = {
    title: h('input', { value: book.title, placeholder: '제목' }),
    author: h('input', { value: book.author, placeholder: '저자' }),
    status: h('select', {}, Object.entries(STATUS).map(([k, v]) => h('option', { value: k, selected: book.status === k ? '' : false }, v))),
    startedAt: h('input', { type: 'date', value: book.startedAt }),
    finishedAt: h('input', { type: 'date', value: book.finishedAt }),
    review: h('textarea', { rows: '3', placeholder: '한줄평 / 감상' }, book.review),
  };
  f.review.value = book.review;
  f.status.addEventListener('change', () => { // 상태 변경 시 날짜 자동 채움
    if (f.status.value === 'reading' && !f.startedAt.value) f.startedAt.value = today();
    if (f.status.value === 'done' && !f.finishedAt.value) f.finishedAt.value = today();
  });

  // 별점
  const starBox = h('div', { class: 'star-input' });
  const drawStars = () => starBox.replaceChildren(...[1, 2, 3, 4, 5].map(n =>
    h('span', { class: n <= book.rating ? 'on' : '', onclick: () => { book.rating = book.rating === n ? 0 : n; drawStars(); } }, '★')));
  drawStars();

  // 메모
  const notesBox = h('div');
  const noteText = h('input', { placeholder: '인상 깊은 문장 / 메모' });
  const notePage = h('input', { type: 'number', min: '0', placeholder: '쪽', style: 'max-width:80px' });
  const drawNotes = () => notesBox.replaceChildren(...book.notes.map(n =>
    h('div', { class: 'note' }, h('div', {}, n.text, n.page ? ` (p.${n.page})` : ''),
      h('span', { class: 'x', onclick: () => { book.notes = book.notes.filter(x => x.id !== n.id); drawNotes(); } }, '✕'))));
  const addNote = () => {
    if (!noteText.value.trim()) return;
    book.notes.push({ id: uid(), page: notePage.value, text: noteText.value.trim(), createdAt: Date.now() });
    noteText.value = ''; notePage.value = ''; drawNotes();
  };
  drawNotes();

  // 표지: 사진/이미지 파일을 골라 작게 줄인 뒤 data URL로 저장 (localStorage 용량 절약)
  const coverBox = h('div');
  const drawCover = () => coverBox.replaceChildren(coverEl({ cover: book.cover, title: '표지 없음' }));
  const coverFile = h('input', { type: 'file', accept: 'image/*', hidden: '' });
  coverFile.addEventListener('change', async () => {
    const file = coverFile.files[0]; coverFile.value = '';
    if (!file) return;
    try { book.cover = await resizeImage(file, 300); drawCover(); err.textContent = ''; }
    catch { err.textContent = '이미지를 불러오지 못했습니다. 다른 사진을 골라 주세요.'; }
  });
  drawCover();

  // 검색 (신규 등록 시에만)
  const results = h('div'); const err = h('div', { class: 'err' });
  const q = h('input', { placeholder: '책 제목·저자로 검색해 자동 입력' });
  const doSearch = async () => {
    if (!q.value.trim()) return;
    err.textContent = ''; results.replaceChildren(h('div', { class: 'a', style: 'padding:8px' }, '검색 중...'));
    try {
      const items = await searchBooks(q.value.trim());
      if (!items.length) { results.replaceChildren(); err.textContent = '검색 결과가 없습니다. 직접 입력해 주세요.'; return; }
      results.replaceChildren(h('div', { class: 'results' }, items.map(it =>
        h('div', { class: 'result', onclick: () => {
          book.cover = it.cover; drawCover(); f.title.value = it.title; f.author.value = it.author; results.replaceChildren();
        } }, it.cover ? h('img', { src: it.cover, alt: '' }) : h('img', { alt: '' }),
          h('div', {}, h('div', {}, it.title), h('div', { class: 'a' }, it.author))))));
    } catch (e) {
      results.replaceChildren(); err.textContent = '검색에 실패했습니다. 직접 입력해 주세요. (' + e.message + ')';
    }
  };
  q.addEventListener('keydown', e => { if (e.key === 'Enter') doSearch(); });

  const save = () => {
    if (!f.title.value.trim()) { err.textContent = '제목을 입력하세요.'; return; }
    Object.assign(book, {
      title: f.title.value.trim(), author: f.author.value.trim(), status: f.status.value,
      startedAt: f.startedAt.value, finishedAt: f.finishedAt.value, review: f.review.value.trim(),
    });
    const prev = state.books;
    state.books = existing ? prev.map(b => b.id === id ? book : b) : [...prev, book];
    try { saveBooks(); }
    catch { state.books = prev; err.textContent = '저장 공간이 부족합니다. 다른 책의 표지를 지우거나 내보내기 후 정리해 주세요.'; return; }
    closeModal(); render();
  };
  const remove = () => {
    if (!confirm(`"${existing.title}"을(를) 삭제할까요?`)) return;
    state.books = state.books.filter(b => b.id !== id); saveBooks(); closeModal(); render();
  };

  openModal([
    h('h2', {}, existing ? '책 정보' : '책 추가'),
    existing ? null : [h('label', {}, '책 검색'), h('div', { class: 'row' }, q, h('button', { class: 'btn', style: 'flex:0 0 auto', onclick: doSearch }, '검색')), results],
    h('label', {}, '표지'),
    h('div', { class: 'cover-edit' }, coverBox, h('div', { class: 'btns' },
      h('button', { class: 'btn', onclick: () => coverFile.click() }, '사진 선택'),
      h('button', { class: 'btn', onclick: () => { book.cover = ''; drawCover(); } }, '표지 지우기'), coverFile)),
    h('label', {}, '제목'), f.title, h('label', {}, '저자'), f.author,
    h('div', { class: 'row' }, h('div', {}, h('label', {}, '상태'), f.status),
      h('div', {}, h('label', {}, '시작일'), f.startedAt), h('div', {}, h('label', {}, '완독일'), f.finishedAt)),
    h('label', {}, '별점'), starBox,
    h('label', {}, '한줄평'), f.review,
    h('label', {}, '독서 메모'), notesBox,
    h('div', { class: 'row' }, noteText, notePage, h('button', { class: 'btn', style: 'flex:0 0 auto', onclick: addNote }, '추가')),
    err,
    h('div', { class: 'actions' },
      existing ? h('button', { class: 'btn danger', onclick: remove }, '삭제') : null,
      h('span', { class: 'spacer' }),
      h('button', { class: 'btn', onclick: closeModal }, '취소'),
      h('button', { class: 'btn primary', onclick: save }, '저장')),
  ]);
}

// 이미지 파일을 가로 maxW px 이하 JPEG data URL로 축소
function resizeImage(file, maxW) {
  return new Promise((resolve, reject) => {
    const url = URL.createObjectURL(file);
    const img = new Image();
    img.onload = () => {
      const scale = Math.min(1, maxW / img.width);
      const c = document.createElement('canvas');
      c.width = Math.round(img.width * scale); c.height = Math.round(img.height * scale);
      c.getContext('2d').drawImage(img, 0, 0, c.width, c.height);
      URL.revokeObjectURL(url); resolve(c.toDataURL('image/jpeg', 0.8));
    };
    img.onerror = () => { URL.revokeObjectURL(url); reject(new Error('load')); };
    img.src = url;
  });
}

// ---------- 내보내기 / 가져오기 ----------
document.getElementById('exportBtn').addEventListener('click', () => {
  const blob = new Blob([JSON.stringify(state.books, null, 2)], { type: 'application/json' });
  const a = h('a', { href: URL.createObjectURL(blob), download: `reading-log-${today()}.json` });
  a.click(); URL.revokeObjectURL(a.href);
});
document.getElementById('importBtn').addEventListener('click', () => document.getElementById('importFile').click());
document.getElementById('importFile').addEventListener('change', async e => {
  const file = e.target.files[0]; e.target.value = '';
  if (!file) return;
  try {
    const data = JSON.parse(await file.text());
    if (!Array.isArray(data) || data.some(b => !b || typeof b.title !== 'string')) throw new Error('형식 오류');
    if (!confirm(`${data.length}권을 가져옵니다. 현재 데이터는 덮어써집니다.`)) return;
    state.books = data.map(b => ({ id: uid(), author: '', cover: '', status: 'want', rating: 0, startedAt: '', finishedAt: '', review: '', notes: [], addedAt: Date.now(), ...b }));
    saveBooks(); render();
  } catch { alert('올바른 독서 기록 JSON 파일이 아닙니다.'); }
});

// ---------- 초기화 ----------
document.getElementById('addBtn').addEventListener('click', () => openBookModal(null));
document.querySelectorAll('.tab').forEach(t => t.addEventListener('click', () => { state.tab = t.dataset.tab; render(); }));
document.addEventListener('keydown', e => { if (e.key === 'Escape') closeModal(); });
render();
</script>
</body>
</html>

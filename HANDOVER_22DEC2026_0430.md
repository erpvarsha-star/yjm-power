# Delegation App (Chief of Staff OS): handover, 22 Dec 2026

Public copy. Personal details and private links are left out on purpose.

## Parts
- Database: Google Sheet "Master Execution & Delegation OS" (private)
- Backend: Apps Script project "Master Execution and delegation" (Code.gs, Index.html, Staff.html)
- Phone app: this repo (index.html, sw.js cos-v6), served by GitHub Pages
- AI: Gemini API, key stored in script properties, never in code

## Decisions
- Personal-use app: fast voice capture plus delegation to people
- Staff tap a private link: Done / Working / Stuck
- WhatsApp by one-tap wa.me link; Business API is Phase 2
- Pick the person, dictate or type, AI only tidies the wording and asks up to 2 questions, user edits and saves

## Status (22 Dec 2026)
- New capture flow is pushed to this repo
- Code.gs in the editor is still VERSION 4.0; the v4.1 fix is not applied
- Deployed backend version not checked; first successful voice task not confirmed

## Root cause of the error
The Gemini model names in v4.0 were rejected (404) when tested on 21 Dec.

## Code.gs v4.1 corrections
Each search string matched exactly once in v4.0. Not yet run on the live script.

1. VERSION '4.0' -> '4.1'
2. const GEMINI_MODELS = ['gemini-3.8-flash', 'gemini-3.6-flash', 'gemini-3.5-flash-lite', 'gemini-3.1-flash-lite', 'gemini-2.5-flash'];
3. PARSE_SCHEMA: after transcript add: questions: { type: 'ARRAY', items: { type: 'STRING' } },
4. required: ['transcript', 'questions', 'tasks'],
5. function parsePrompt_(ownerHint) {
6. Replace the line starting 'Return JSON only: with:
~~~js
    (ownerHint ? 'The speaker pre-selected this person as the owner: ' + ownerHint + '. Use them as owner for every task unless the text clearly hands a task to someone else.' : ''),
    'Return JSON only: {"transcript": "...", "questions": [...], "tasks": [...]}.',
    'questions: ask at most 2 short one-line English questions, ONLY when something essential is missing or ambiguous (who should do it when no owner is clear, what exactly is meant, or a deadline for something that is clearly time-bound). Never ask about things you can sensibly default. If the text is clear, return an empty array. Even when you ask questions, still return your best-guess tasks.',
~~~
7. In sanitizeParsed_, replace the return line with:
~~~js
  const questions = (parsed.questions || []).map(q => String(q || '').trim().slice(0, 200)).filter(Boolean).slice(0, 2);
  return { transcript: String(parsed.transcript || '').trim(), tasks: tasks, questions: questions };
~~~
8. case 'parse_text': return parseInput_({ text: b.text, owner: b.owner, source: b.source || 'Typed' });
9. parsePrompt_(), PARSE_SCHEMA -> parsePrompt_(String(inp.owner || '').trim()), PARSE_SCHEMA
10. return { inboxId: inboxId, transcript: res.transcript, tasks: res.tasks, questions: res.questions };
11. Replace the whole callGemini_ function with:
~~~js
function discoverModels_(key) {
  try {
    const res = UrlFetchApp.fetch('https://generativelanguage.googleapis.com/v1beta/models?pageSize=200', { headers: { 'x-goog-api-key': key }, muteHttpExceptions: true });
    if (res.getResponseCode() !== 200) return [];
    const list = (JSON.parse(res.getContentText()).models || []).filter(m => (m.supportedGenerationMethods || []).indexOf('generateContent') >= 0)
      .map(m => String(m.name || '').replace('models/', ''))
      .filter(n => /^gemini-\d+(\.\d+)?-flash(-lite)?$/.test(n));
    const ver = n => parseFloat((n.match(/^gemini-(\d+(?:\.\d+)?)/) || [0, 0])[1]);
    return list.sort((x, y) => (ver(y) - ver(x)) || ((x.indexOf('lite') >= 0) - (y.indexOf('lite') >= 0)));
  } catch (e) { return []; }
}

function callGemini_(parts, systemText, schema) {
  const key = prop_('GEMINI_API_KEY');
  if (!key) throw new Error('Gemini key not set. Open More > Settings in the app and paste it.');
  const first = prop_('GEMINI_MODEL');
  const payload = JSON.stringify({
    systemInstruction: { parts: [{ text: systemText }] },
    contents: [{ role: 'user', parts: parts }],
    generationConfig: { responseMimeType: 'application/json', responseSchema: schema, temperature: 0.2 },
  });
  const tried = [];
  const errs = [];
  const attemptModel = (model) => {
    tried.push(model);
    const url = 'https://generativelanguage.googleapis.com/v1beta/models/' + encodeURIComponent(model) + ':generateContent';
    for (let attempt = 0; attempt < 2; attempt++) {
      const res = UrlFetchApp.fetch(url, {
        method: 'post', contentType: 'application/json', headers: { 'x-goog-api-key': key },
        muteHttpExceptions: true, payload: payload,
      });
      const code = res.getResponseCode();
      const txt = res.getContentText();
      if (code === 200) {
        if (model !== first) setProp_('GEMINI_MODEL', model);
        const data = JSON.parse(txt);
        const cand = (data.candidates || [])[0] || {};
        const text = (((cand.content || {}).parts || [])[0] || {}).text;
        if (!text) throw new Error('Gemini returned nothing. Try again.');
        return { ok: true, value: JSON.parse(text) };
      }
      errs.push(model + ' ' + code);
      if (code === 404 || code === 400 && /not found|not supported|no longer available/i.test(txt)) return { ok: false };
      if (code === 429 || code >= 500) { Utilities.sleep(1200); continue; }
      throw new Error('Gemini ' + code + ' (' + model + '): ' + txt.slice(0, 200));
    }
    return { ok: false };
  };
  const order = [];
  [first].concat(GEMINI_MODELS).forEach(m => { if (m && order.indexOf(m) < 0) order.push(m); });
  for (let i = 0; i < order.length; i++) { const r = attemptModel(order[i]); if (r.ok) return r.value; }
  const found = discoverModels_(key).filter(m => tried.indexOf(m) < 0);
  for (let i = 0; i < found.length && i < 4; i++) { const r = attemptModel(found[i]); if (r.ok) return r.value; }
  throw new Error('Gemini has no usable model for this key. Tried: ' + errs.join(', ') + '. Check the key at aistudio.google.com.');
}
~~~

## Next
1. Apply v4.1, save, then Deploy > Manage deployments > edit > New version.
2. Reopen the app, pick a person, dictate, tap Write it up.

# Raizo AI | وكيل التسويق من M Ismael

صفحة سؤال وجواب عن التسويق فقط: 4 أسئلة لكل زائر، بدون تسجيل دخول.

- `index.html`: الواجهة، على GitHub Pages.
- `supabase/functions/marketing-agent`: السيرفر، يستدعي Claude Haiku 5.5 ويطبق الحدود.

الحدود (بأول ملف السيرفر): 4 لكل زائر، 12 باليوم لكل شبكة، 40 باليوم للكل.

مفتاح Claude محفوظ في Supabase باسم `ANTHROPIC_API_KEY`. لا تضعه في هذا المستودع أبداً.

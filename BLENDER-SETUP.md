# تشغيل Blender بالكلام عبر Claude Code

**الحزمة:** 94 مهارة من `arjun988/blender-skills` (رخصة MIT). ثُبّتت يوم 1 ديسمبر 2026 في `.claude/skills/`، والرخصة في `LICENSE-blender-skills.txt`.
- **ابدأ دائماً بمهارة المدير `blender-director`:** تخطط العمل، ثم توزّعه على المهارات المتخصصة، ثم تنفّذه داخل Blender.
- **المجلد المشترك `references/`:** خط الإنتاج، وأدوات MCP، وحدود عدد المضلعات، وقوائم الفحص.

**مكان العمل:** Blender يعمل على جهازك أنت، لا في جلسة السحابة. لذلك تُنفَّذ الخطوات التالية مرة واحدة على جهازك (ويندوز).

## 1. المتطلبات
- **Git:** تحقق بالأمر `git --version`.
- **Blender** 3.0 أو أحدث، مجاني من blender.org.
- **Claude Code** على جهازك.

## 2. ضع المهارات في مجلد مشروع Blender
افتح PowerShell داخل مجلد مشروعك، ثم:
```
git clone https://github.com/sahal2aljuhani/claude-settings.git
mkdir .claude -Force
Copy-Item -Recurse -Force "claude-settings\.claude\skills" ".claude\skills"
```
(يمكنك بدلاً من ذلك نسخها من المصدر الأصلي: `git clone https://github.com/arjun988/blender-skills.git`.)

## 3. ثبّت أداة uv
```
powershell -c "irm https://astral.sh/uv/install.ps1 | iex"
```

## 4. ثبّت إضافة BlenderMCP داخل Blender
1. نزّل ملف `addon.py` من github.com/ahujasid/blender-mcp.
2. في Blender: Edit ← Preferences ← Add-ons ← Install، ثم اختر الملف.
3. فعّل الإضافة «Interface: Blender MCP».
4. داخل المشهد اضغط N، ثم افتح تبويب BlenderMCP، ثم اضغط **Connect to Claude**.

## 5. عرّف Claude Code على الموصل
```
claude mcp add blender -- cmd /c uvx --python 3.11 blender-mcp
```

## 6. أول مشهد
**احفظ ملف ‎.blend قبل كل جلسة**، لأن الموصل يشغّل أوامر داخل Blender. ثم اكتب لـ Claude Code مثلاً:
> استخدم blender-director: خطط واعمل صندوق خيال علمي جاهز للعبة على Unity، 1500 مثلث، خامات واقعية PBR، وصدّره FBX

**إذا علقت:**
- **إذا صار يشرح لك أين تضغط بدل أن ينفّذ:** قل له «Use Blender MCP tools».
- **إذا فشل أول أمر:** أعده، فأول طلب يأخذ وقتاً أحياناً.
- **إذا لم يتصل:** تأكد أنك ضغطت Connect to Claude داخل Blender.
- **لا تشغّل الموصل في برنامجين معاً:** Claude Code أو Cursor، واحد منهما فقط.

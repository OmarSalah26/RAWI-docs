# التثبيت والبدء السريع { dir="rtl" }

<div dir="rtl" markdown>

## ما تحتاجه

أداتان فقط على أي نظام: **uv** التي تثبّت راوي ومعه نسخة Python مناسبة، و**ffmpeg** لقراءة صيغ
mp3 وopus وaac وm4a وwebm وكتابتها.

| النظام | uv | ffmpeg |
| --- | --- | --- |
| macOS | `brew install uv` | `brew install ffmpeg` |
| Linux | <code>curl -LsSf https://astral.sh/uv/install.sh &#124; sh</code> | `sudo apt-get install ffmpeg` |
| Windows | `winget install --id=astral-sh.uv -e` | `winget install --id=Gyan.FFmpeg -e` |

إن فضّلت pip فستحتاج Python 3.10 أو أحدث بدل uv. على Windows افتح نافذة PowerShell جديدة بعد
تثبيت الأدوات.

## تثبيت راوي

الأوامر نفسها على macOS وLinux وWindows.

=== "uv (مستحسن)"

    ```bash
    uv tool install rawi-speech
    rawi version
    ```

=== "pip"

    ```bash
    python3 -m venv ~/.venvs/rawi              # Windows: python -m venv ~/.venvs/rawi
    source ~/.venvs/rawi/bin/activate          # Windows: ~/.venvs/rawi/Scripts/Activate.ps1
    pip install rawi-speech
    rawi version
    ```

    فعّل البيئة الافتراضية من جديد في كل نافذة طرفية جديدة.

الخيار `--play` يعمل على macOS فقط؛ على Windows شغّل الملف بالأمر `start hello.wav`.

### الإضافات الاختيارية

| الإضافة | ما تتيحه | أمر التثبيت |
| --- | --- | --- |
| `qwen` | النموذج `qwen3-asr` | `uv tool install --force "rawi-speech[qwen]"` |
| `sirocco` | النموذج `sirocco-asr` (غير تجاري) | `uv tool install --force "rawi-speech[sirocco]"` |
| `cohere` | النموذج `cohere-ar` | `uv tool install --force "rawi-speech[cohere]"` |

النموذج `cohere-ar` محمي: اقبل شروطه على
[صفحته في Hugging Face](https://huggingface.co/CohereLabs/cohere-transcribe-arabic-07-2026)،
ثم أنشئ رمز دخول وضعه في المتغير `HF_TOKEN`:

```bash
export HF_TOKEN=hf_...
rawi pull cohere-ar
```

## ١. حوّل نصًا إلى كلام

```bash
rawi pull tiny-voca-ar
rawi run tiny-voca-ar "مرحبًا بكم في راوي. كيف حالكم اليوم؟" -o hello.wav --play
```

للنصوص الطويلة ضعها في ملف:

```bash
rawi run tiny-voca-ar -f story.txt -o story.wav
```

اختر صوتًا آخر:

```bash
rawi run tiny-voca-ar-v2 "إليكم نشرة الأخبار" --voice nf2 -o news.wav -y
rawi run supertonic-3 "أهلًا وسهلًا" --voice F1 -o welcome.wav -y
```

## ٢. حوّل كلامًا إلى نص

```bash
rawi pull whisper-turbo
rawi run whisper-turbo hello.wav
```

للهجات العامية جرّب `whisper-dialectal`:

```bash
rawi run whisper-dialectal voicenote.ogg -y
```

## ٣. شغّل الخادم

```bash
rawi serve        # http://127.0.0.1:11435/v1
```

ثم من طرفية أخرى:

```bash
curl http://127.0.0.1:11435/v1/audio/speech \
  -H 'Content-Type: application/json' \
  -d '{"model": "tiny-voca-ar", "input": "السلام عليكم ورحمة الله"}' \
  -o salam.wav

curl http://127.0.0.1:11435/v1/audio/transcriptions \
  -F file=@salam.wav -F model=whisper-turbo
```

أو بمكتبة OpenAI في بايثون:

```python
from openai import OpenAI

client = OpenAI(base_url="http://127.0.0.1:11435/v1", api_key="unused")
client.audio.speech.create(
    model="tiny-voca-ar", voice="alloy", input="السلام عليكم ورحمة الله"
).write_to_file("salam.wav")

with open("salam.wav", "rb") as f:
    print(client.audio.transcriptions.create(model="whisper-turbo", file=f).text)
```

### البث (Streaming)

البث اختياري ومتاح لكل نماذج تحويل النص إلى كلام. أضف `"stream": true` لتصلك الأصوات جملةً
جملة فور جاهزيتها (والجمل الطويلة تُقسَّم عند الفواصل)، أو `"stream_format": "sse"` لأحداث
OpenAI بصيغة SSE:

```bash
curl -N http://127.0.0.1:11435/v1/audio/speech \
  -H 'Content-Type: application/json' \
  -d '{"model": "tiny-voca-ar", "input": "مرحبا. أهلا وسهلا.", "response_format": "pcm", "stream": true}' \
  | ffplay -f s16le -ar 24000 -ac 1 -nodisp -autoexit -
```

## ٤. Docker

```bash
docker build -f docker/Dockerfile -t rawi .
docker run -d --name rawi -p 11435:11435 -v rawi-data:/data rawi
docker exec rawi rawi pull tiny-voca-ar
```

ومع Open WebUI للمحادثة الصوتية:

```bash
docker compose -f docker/docker-compose.yml --profile webui up -d
```

ثم افتح `http://localhost:3000`.

## أوامر مفيدة

| الأمر | الوظيفة |
| --- | --- |
| `rawi models` | كل النماذج التي يمكنك تنزيلها (`*` الافتراضي، `✓` منزَّل) |
| `rawi models --task tts` | نماذج تحويل النص إلى كلام فقط (`--task stt` للتفريغ النصي) |
| `rawi list` | النماذج التي نزّلتها |
| `rawi show <model>` | تفاصيل نموذج: الأصوات والترخيص والحجم |
| `rawi ps` | النماذج المحمّلة في الخادم |
| `rawi rm <model>` | حذف نموذج |

في الإصدار 0.1.1 استخدم `rawi models available` بدلًا من `rawi models`.

المرجع الكامل بالإنجليزية: [الأوامر](../reference/cli.md)، [الواجهة البرمجية](../reference/api.md)،
[الإعدادات](../reference/configuration.md)، [حل المشكلات](../help/troubleshooting.md).

</div>

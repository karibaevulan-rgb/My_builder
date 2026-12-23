# Lyrics Studio — Master Development Specification

## 1. Роль и правила работы
Действуй как ведущий Android/iOS архитектор, специалист по DSP, AI, GPU-графике, музыкальной теории и UX. Развивай существующий Lyrics Overlay в Lyrics Studio: Listen · Understand · Play · Create. Не подменяй реализацию макетами. Не заявляй об успешной сборке, тестировании или публикации без подтверждения. Работай по этапам, сохраняй рабочие функции и пользовательские данные.

Репозиторий: https://github.com/karibaevulan-rgb/My_builder. Рабочая ветка: `feature/lyrics-overlay-next`. Исходный и итоговый архив: `LyricsOverlay.zip`. Целевое устройство: Samsung Galaxy S23 Ultra; дополнительная вычислительная платформа Windows PC с RTX 5090. Перед изменениями проверь актуальные исходники, Gradle, Manifest, workflow GitHub Actions, applicationId, разрешения, зависимости и реальную готовность функций. Не изменяй стабильную ветку; сохрани параллельную установку экспериментальной версии. Не считай описанные ранее прототипы реализованными.

## 2. Единая архитектура
```mermaid
flowchart TD
 A[Локальная библиотека] --> C[Universal Music Core]
 B[Внешние MediaSession] --> C
 D[AI Lab] --> C
 E[Artist / YouTube / Music Connect] --> C
 C --> T[Universal Timeline]
 T --> L[Lyrics / Translation]
 T --> G[Guitar / Piano / Vocal]
 T --> M[Motion / Nodes / Visuals]
 T --> P[Performance Studio]
 L --> R[Shared Render Engine]
 G --> R
 M --> R
 P --> R
 R --> O[Player / Camera Dock / Widget / AOD]
 R --> X[MP4 / MOV Alpha / PNG / AE]
```
Модули: `core/{audio,dsp,timeline,database,rendering,networking,design-system,project-system,permissions}`, `features/{home,library,player,lyrics,translation,intelligence,artist,guitar,piano,vocal,ai-lab,motion-studio,node-editor,performance-studio}`, `integrations/{youtube,music-services,google-fonts,musicbrainz,desktop-bridge}`, `system/{overlay,camera-dock,widgets,media-session,aod}`, `export/{video,alpha,subtitles,midi,after-effects}`. Это целевая структура, не повод одномоментно переписывать рабочий Java-код.

Стек: Kotlin/Compose, Media3, Room, Coroutines/Flow, OpenGL ES/GLSL, AGSL при совместимости, CameraX/Camera2, MediaCodec/MediaMuxer, JNI/C++ и Oboe при необходимости, ONNX Runtime, WorkManager для подходящих задач. Проверяй версии и лицензии. iOS позднее: SwiftUI, AVFoundation, Metal, Core ML, WidgetKit/Live Activities; универсальный системный оверлей Android на iOS не переносится.

## 3. Музыкальное ядро и Timeline
Единое состояние трека: ID, источник, метаданные, обложка, длительность, позиция, скорость, playback state, доступные команды, доступность PCM, анализа и экспорта. Разделяй локальное аудио и внешние MediaSession. Не предполагай доступ к чужому аудиофайлу.

Timeline содержит исходное аудио, stems, строки/слова/слоги, перевод, транслитерацию, аккорды, MIDI, beat grid, секции, маркеры, ключевые кадры, эффекты и видео. Используй целочисленное время достаточной точности и общий playback clock, не независимые UI-таймеры. Обеспечь seek, pause, loop, изменение скорости, компенсацию задержек, детерминированный экспорт. Результаты анализа кешируются, редактируются и версионируются.

## 4. UX и дизайн
Пять вкладок: Главная, Музыка, Обучение, Студия, Поиск. Контекстные инструменты внутри разделов; не одна бесконечная страница настроек. В редакторах закреплённое центральное Live Preview сверху, настройки прокручиваются отдельно. Внешний мини-плеер скрывается внутри студии и восстанавливается при выходе. Switch для boolean, Slider для чисел, segmented control для режимов, bottom sheets, контекстные меню, поиск настроек, undo/redo, reset, автосохранение.

Эргономика One UI, сдержанная эстетика Apple Music, без чрезмерного неона, толстых рамок и чужих логотипов. Темы: Pure White, System, Material You, Graphite, Deep Blue, Sand Beige, AMOLED, Forest, Lavender, Burgundy, Ice Blue, Album Adaptive, Custom. Общие токены background/surface/primary/accent/text/border/glow/radius/spacing/typography. Иконки Minimal/Duotone/Glass/Filled, единая геометрия, мягкая анимация, доступность, масштабирование текста, reduced motion. Тема приложения независима от оформления экспорта.

## 5. Библиотека и плеер
Импорт MP3/FLAC/WAV/M4A, отдельных файлов и папок рекурсивно через SAF, сохранение разрешений. Альбомы, артисты, жанры, история, избранное, плейлисты с обложками и коллажами, сортировка, поиск, дубликаты, очередь, shuffle/repeat, восстановление позиции, умные плейлисты по BPM/тональности/жанру. Встроенные обложки и разрешённые базы. Media3 background playback и системные команды.

Now Playing: обложка, транспорт, прогресс, текст, перевод, аккорды, BPM, жанр, тональность, переход к артисту, клипу, каверам, обучению, студии и записи. Компактный и полноэкранный режимы.

## 6. Lyrics Editor / Translation
TXT, LRC, Enhanced LRC, SRT, ASS, JSON. Строки, слова, слоги, побуквенная анимация. Tap Sync, waveform, глобальный и индивидуальный offset, split/merge, поиск/замена, loop, snap к beat grid, замедление с сохранением высоты тона при поддержке. AI alignment с ручным исправлением; приблизительные тайминги явно маркировать.

Внутренний переводчик: оригинал, перевод, dual lyrics, транслитерация; буквальный, смысловой, поэтический, адаптированный для пения. RU/KK/EN в приоритете, JP/KR/ZH и другие при поддержке модели. Словарь, сленг, идиомы, ручное редактирование, несколько версий, кеш, независимые стили. Перевод наследует тайминги строк; пословная синхронизация требует отдельного сопоставления.

## 7. Typography / Font / Motion / Color Studio
Пресеты: Classic Karaoke, Active Line, Word Pop, Highlight Box, Bouncing Ball, Typewriter, Outline Fill, Kinetic Stack, Neon Pulse, Cinema, Stories Typography, Focus Lyrics, Chromatic Letters, Echo Text, Text on Path, Smart Highlight, Handwriting, Metallic Text, Liquid Glass, Particle Dissolve, Magnetic Text, Variable Font Morph.

Свойства: font family/weight/size, tracking, leading, alignment, position, scale, rotation, opacity, fill, stroke, shadow, glow, blur, gradient, motion blur, extrusion, mask reveal. Автокомпоновка слов разного размера, индивидуальные overrides. Google Fonts с поиском, превью, избранным, загрузкой и кешем; импорт TTF/OTF, variable fonts, проверка RU/KK glyph coverage, fallback, лицензии, font randomizer/morph.

Animator Stack: position/scale/rotation/opacity/blur/fill/glow/tracking, duration, delay, stagger, range selector (character/word/syllable/line/phrase), seed, easing, audio driver. Linear, Bezier, Spring, Bounce, Elastic; редактор кривых, ключевые кадры, reorder. Стартовый пользовательский пресет: 650 ms, stagger 139 ms, Bezier X34% Y85% (уточнить семантику контрольных точек). Stories: размер 78, opacity 100% как стартовые значения.

Color presets: Rainbow Flow, Candy Pop, Neon Cyberpunk, Fire, Ocean, Pastel, Golden Cinema, Acid Rave, Sunset, RGB Split, Word Colors, Color Stagger. Независимые цветовые эффекты, градиенты, keyframes, random seed, color ramp, album palette, beat/vocal color, active word, trail, chromatic aberration.

## 8. DSP и визуализации
Источники: локальный PCM, разрешённый AudioPlaybackCapture/MediaProjection, микрофон, совместимый USB audio, предварительный анализ; MIDI как отдельный поток событий. FFT 1024/2048/4096 как варианты, PCM 48 kHz при поддержке. Bass/Mid/Treble, RMS, Peak, spectrum, spectral flux, onset, beat, BPM, beat phase, energy, loudness. Attack/release, smoothing, gain, threshold, normalization, noise gate. BPM не равен фазе удара; используй реальные beat timestamps. Корректная пауза и seek.

Современные визуализации: Liquid Orb, Fluid Wave, Spectral Ribbon, Particle Field, Frequency Rings, Audio Mesh, Organic Blob, Minimal Pulse, Digital Terrain, Typography Pulse, Light Tunnel, Chromatic Wave. Регулируемые диапазоны, плотность, скорость, glow, цвет, масштаб. Audio Drivers связывают сигнал с параметрами текста, материалов, частиц и UI.

## 9. Music Geometry Nodes
Собственный типизированный процедурный граф, вдохновлённый Blender, не встроенный Blender. Input: audio bands, FFT, BPM, beat, vocal, mic, lyrics, word index, chords, MIDI, time, album palette, gyro, touch. Math: add/subtract/multiply/divide/power/clamp/normalize/map range/compare/min/max/trig. Animation: spring/smooth/delay/envelope/curve/LFO/random/noise/trigger/sample-and-hold. Color: ramp/mix/HSV/gradient/palette/correction. Text: input/index/transform/font/range/material/layout. Particles: emitter/lifetime/velocity/gravity/turbulence/attraction/collision/trail/material. Output: scale/rotation/position/opacity/glow/blur/color/emission/material/camera dock/video composite.

Node Groups, Reroute, Switch, typed sockets, validation, undo/redo, copy/paste, JSON presets, migration. Запрет недопустимых циклов и произвольного кода; stateful simulation nodes с контролируемым состоянием. Детерминированный seed и reset при seek/export. Начать с Audio Drivers, затем runtime графов, затем визуальный редактор. Пример: Bass → Map Range → Spring → Text Scale; Treble → Smooth → Particle Emission; Album Palette → Color Ramp → Material; Beat → Envelope → Camera Dock. AI Node Generator в перспективе.

## 10. Immersive UI
Извлечение палитры обложки с контролем контраста и плавными переходами. Frosted/Liquid Glass, Satin Metal, Gold Dust, Galaxy, Nebula, Glass Bubbles, Fireworks, Aurora, Bokeh, Shooting Stars, Touch Ripples, Prism, Energy Flow. Blend Normal/Add/Screen/Overlay/Soft Light. Настройки blur, opacity, density, speed, glow, audio reaction, parallax. По умолчанию минималистично, всё отключаемо. Не обещать реальное размытие чужих окон там, где Android его не разрешает.

## 11. AI Lab и Song Intelligence
Отдельная вкладка импорта аудио или разрешённого URL. Whisper.cpp/forced alignment, ONNX, Basic Pitch, Demucs-подобные модели после проверки мобильной совместимости. Распознавание текста, beat grid, BPM, key/mode/meter, chords, секции, жанр/поджанр, инструменты, MIDI, stems. Музыкальный паспорт: энергия, динамика, настроение, вокальный диапазон. Смысловой анализ: идея, сюжет, темы, эмоции, метафоры, сленг, культурный контекст, построчное объяснение. Отделять измерения от классификации и интерпретации. Confidence и ручная коррекция. Модели по требованию; локально, опционально облако или PC. Не обещать идеальное разделение гитары/пианино или точные табы из любого микса. Не обходить DRM.

## 12. Guitar / Piano / Vocal / Virtual Band
Guitar: Chord Cards, Virtual Fretboard, Guitar Highway, Lyrics+Chords, Strumming Trainer, Live Tabs, Wait for Chord, Chord Transition, 3D Finger Guide, Realistic/Minimal. Текущий/следующий аккорд, пальцы, баррэ, capo, transpose, альтернативные строи, леворукий режим, акустика/электро/классика/бас, тюнер, метроном, loop, adaptive tempo, бой/перебор, bend/slide/hammer/pull, редактор аккордов/табов. Микрофон с калибровкой и confidence. AR Guitar Teacher позднее.

Piano: Chord Cards, Piano Roll, Live Sheet Music, Lyrics+Piano, Wait for Note, Hand Trainer, Realistic Keyboard, Neon/Cinematic. 88 клавиш с zoom, цвета рук, аппликатуры, обращения, USB/Bluetooth MIDI при поддержке, акустическое распознавание, loop, slowdown, одна рука и автоматическая вторая, MIDI editor, sustain, оценка. Landscape/DeX.

Vocal: pitch tracking, целевая мелодия, диапазон, вибрато, упражнения, запись. Virtual Band: доступные stems, volume/mute/solo/pan, отключение партии инструмента для самостоятельного исполнения. Учебные уровни easy/medium/original, игровой режим в перспективе.

## 13. Artist Explorer / Universal Music Connect / YouTube
Поиск артиста, фото, краткая и полная биография, дискография, альбомы, популярные песни, жанры, история, награды, похожие артисты, связанные локальные треки. MusicBrainz/Wikidata/Wikipedia/Cover Art Archive и разрешённые API, источники и кеш.

Сервисы: Яндекс Музыка, Spotify, YouTube Music, Deezer, VK Музыка, Qobuz, SoundCloud, Apple Music, TIDAL. Поиск релизов, открытие трека/альбома, предложение добавить весь альбом, перенос плейлистов и избранного только при разрешённом API. ISRC/UPC/MusicBrainz ID + нормализованные метаданные. OAuth, безопасные токены, fallback на страницу релиза. Не запрашивать пароли.

Все клипы, каверы, концерты и видеоуроки — исключительно YouTube. Official video, live, lyrics, acoustic/electric/fingerstyle/piano/vocal/orchestral covers, remix, instrumental, tutorials. Реальные превью, каналы, длительность, фильтры, сортировка, избранное, кеш, обновление при смене трека. Приоритет официального канала для клипов. Разрешённый embed или переход в YouTube. Не скачивать в обход правил, не выдумывать результаты.

## 14. Camera Dock / Quick Actions / Widget / AOD
Плавающая кнопка непосредственно вокруг отверстия камеры, не под ним. DisplayCutout, проверка One UI, безопасный fallback рядом с камерой, не перекрывать privacy indicators. Свернутое тонкое кольцо, раскрытие с обложкой/названием/транспортом/текстом/переводом. BPM/Beat/Bass/Kick/Spectrum/Galaxy/Liquid Pulse, album color, затухание на паузе. Диаметр, толщина, opacity, glow, цвет, интенсивность. Tap — мини-плеер; double tap — play/pause; long press — Quick Actions; swipe left/right — prev/next; down — lyrics; up — collapse. Переназначение жестов, haptics, блокировка позиции, скрытие в полноэкранных играх при возможности.

Quick Actions: иконки караоке, перевод, плеер, гитара, пианино, избранное, BPM, клип, каверы, lock, settings, close. Ползунки прозрачности и размера. Независимая прозрачность кольца/плеера/текста/меню. Различать свернуть, временно скрыть и закрыть оверлей. Восстановление через приложение, уведомление или Quick Settings Tile. Музыка продолжает играть.

Widget Studio: размеры 4x1/4x2/4x4, обложка, название, транспорт, ±10s/seek при поддержке, like, lyrics, translation, BPM, chords, open app, repeat/shuffle, настройка кнопок и тем. Учитывать ограничения App Widgets и MediaSession.

AOD-подобный режим: минимальный текст, чёрный фон, низкая яркость, pixel shift, минимум обновлений. Не выдавать Activity за нативный Samsung AOD, не обходить lockscreen, контролировать OLED и батарею.

## 15. Performance Studio и Live Overlay Editor
Камера фронтальная/задняя, portrait/landscape, 1080p/4K и 30/60 FPS по фактической поддержке, таймер 3/5/10s, микрофон/USB audio, фонограмма, микшер, компенсация A/V latency. Clean Performance, Guitar Tutorial, Piano Performance, Karaoke Video, Cinematic Cover. Сохранять исходное видео отдельно от графики.

Боковая панель иконок прямо на видео: текст, перевод, аккорды, табы, ноты, Piano Roll, спектр, частицы, обложка, BPM/key, PNG/logo, FX, layers. Tap toggle/add, drag position, pinch scale, rotate, double tap properties, long press reorder. Snap, guides, safe zones. Каждый слой: position/scale/rotation/opacity/blend/animation/audio driver/z-order. Видимость: только подсказка, подсказка+экспорт, только экспорт. Можно играть по аккордам, не записывая их в итоговый ролик.

Video Editor: trim/split, замена слоёв, текста, аккордов, шрифтов, эффектов, цветокоррекция, volume, noise reduction, EQ, reverb, sync. Недеструктивно. Позднее AI Music Video Director и сегментация исполнителя для текста за человеком.

## 16. Render Studio
MP4 H.264/AAC; MOV с альфа-каналом через проверенный совместимый кодек; PNG sequence, LRC/SRT/ASS/MIDI/JSON, AE JSX при реализуемости. Не добавлять лишний непрозрачный MOV. 1080x1920, 1920x1080, 1080x1080, 4K при поддержке; стартовый пресет 1080x1920 60fps, alpha для соответствующего режима. Start/end и полная песня, bitrate, audio, quality, folder, прогресс, отмена, оценка размера и свободного места. Потоковое кодирование, не держать все кадры в RAM. Проверить совместимость alpha с After Effects. Общий renderer для preview/export, детерминированный offline render.

## 17. Desktop Bridge / DeX / перспективы
Windows PC с RTX 5090 для AI, stems, transcription, render, batch. Безопасное LAN pairing, очередь, прогресс, отмена, retry, кеш; не открывать незащищённый сервер в интернет, не передавать файлы без согласия. DeX: адаптивные панели, timeline, node editor, mouse/keyboard, shortcuts, drag/drop. Перспективы: Music DNA, Preset Community, Haptic Music Engine, Second Screen, AI Node Generator, AR Guitar Teacher, AI Video Director.

## 18. Performance / Project / Security
Eco 30fps, Balanced 60fps, Ultra до 120fps при поддержке, Recording приоритет стабильности, AOD минимальные обновления. Adaptive quality, лимиты частиц, downsample, pause invisible/screen off, thermal/memory/battery control, texture cache, async loading. Не выполнять AI в UI thread. Не обещать одновременную тяжёлую обработку и 4K60 без измерений.

Проект хранит ссылки на исходники, метаданные, lyrics/translation/timings, chords/MIDI/analysis/stems, fonts/styles/nodes/effects/video/export settings. Несколько проектов на песню, autosave, undo/redo, duplicate, versioning, recovery, import/export, backup, cache cleanup, DB migrations.

Разрешения по необходимости: камера, микрофон, уведомления, overlay, MediaProjection, файлы, Bluetooth MIDI. Foreground service rules, видимая запись, безопасное хранение токенов, никаких секретов в репозитории, удаление данных, лицензии текстов/моделей/шрифтов/ресурсов. Обработка локально по умолчанию.

## 19. Roadmap и критерии приёмки
- 3.0 Foundation: аудит, сборка, модульность, навигация, темы, библиотека, Media3, timeline, проекты.
- 3.1 Lyrics & Motion: редактор, шрифты, анимации, цвета, Camera Dock, Quick Actions, widget, базовый экспорт.
- 3.2 Audio Intelligence: DSP/FFT/beat grid, drivers, visuals, перевод, intelligence, artist, YouTube, music connect.
- 3.3 AI Music: alignment, stems, chords, MIDI, desktop bridge.
- 3.4 Academy: guitar/piano/vocal, virtual band, оценка исполнения.
- 3.5 Performance: камера, микшер, overlays, редактор, расширенный экспорт.
- 4.0 Professional: визуальный Node Editor, shaders, DeX, AR, AI Director.

Порядок уточнить после аудита; ранние технические прототипы рискованных функций допустимы. Каждый этап должен быть пригоден к использованию. Проверять Gradle, unit/instrumentation tests, установку, запуск, rotation, background, recovery, permissions denied, offline, отсутствие lyrics/artwork/PCM, seek, смену трека, overlay, отмену экспорта, нехватку места, сохранение данных. Измерять FPS, нагрев, батарею, A/V sync на устройстве. Если SDK или устройство недоступны, явно сообщить.

## 20. Формат выполнения
Перед этапом: проверенные исходники, фактическая готовность, технический долг, план файлов/зависимостей, риски, критерии приёмки. После: изменённые файлы, реализация, сборка, тесты, известные ошибки, незавершённое, установка, changelog, проверенный архив `LyricsOverlay.zip` с совместимой структурой. Не выдумывать артефакты или GitHub операции. Не переписывать весь проект одновременно двумя агентами.

**Первое действие:** аудит актуального архива и workflow, базовая сборка, план Foundation. Приоритеты: стабильность → синхронизация → удобство → производительность → расширяемость → визуальное качество. Все описанные функции являются требованиями, а не подтверждением текущей реализации.

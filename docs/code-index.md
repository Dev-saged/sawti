# code-index (يُولَّد تلقائياً — لا تقرأه كاملاً)

> الاستعمال: `Grep "اسم_الرمز" docs/code-index.md` ثم Read بنطاق أسطر من الملف الناتج.

<!-- repomap:auto:start (tools/repomap.py — لا تعدّل يدوياً) -->
## Code index (auto)
> 24 ملفاً · 4958 سطراً. للتفاصيل: Grep باسم الرمز ثم Read بنطاق أسطر، لا تقرأ الملفات الكبيرة كاملة.
> الأكبر: TranscriptViewer.tsx 1156 · server.ts 735 · exportUtils.ts 524 · App.tsx 517 · AudioRecorder.tsx 358 · AIToolsModal.tsx 273 · FileUploader.tsx 170 · LanguageSelector.tsx 159

### ./
- index.html (23)
- metadata.json (10)
- package.json (43)
- server.ts (735): handleFileUpload, handleChunkUpload, getGeminiClient, extractYouTubeId, normalizeAudioWithFfmpeg, sleep, formatUserFriendlyErrorMessage +3
- tsconfig.json (29)
- vite.config.ts (23)
### .github/workflows/
- repomap.yml (41)
- unpack-zip.yml (79)
### src/
- App.tsx (517): App
- index.css (11)
- main.tsx (6)
### src/components/
- AIToolsModal.tsx (273)
- AudioRecorder.tsx (358)
- FileUploader.tsx (170)
- HistoryDrawer.tsx (154)
- LanguageSelector.tsx (159)
- TranscriptViewer.tsx (1156)
- YouTubeInput.tsx (146)
### src/utils/
- audioProcessor.ts (123): audioBufferToWav, writeString, optimizeAudioFile
- chunkUploader.ts (70): uploadFileInChunks
- exportUtils.ts (524): exportToWord, exportToSRT, exportToVTT, exportToTXT, exportToPDFPrint
- httpClient.ts (104): apiRequest
- storage.ts (58): getSavedTranscriptions, saveTranscriptionToHistory, updateTranscriptionInHistory, deleteTranscriptionFromHistory, clearTranscriptionHistory
### tools/
- repomap.py (146): files, symbols, build, main
<!-- repomap:auto:end -->

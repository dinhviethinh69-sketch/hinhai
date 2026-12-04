# Hướng dẫn sử dụng bộ công cụ Video & AI Edit (`d:\HINH AI EDIT`)

Toàn bộ 17 repository đã được cài đặt tách biệt, sẵn sàng chạy thực tế (GPU NVIDIA Quadro T2000 — CUDA 12.6/12.7).

> **Lưu ý chung khi mở terminal mới:** Thư mục `d:\HINH AI EDIT\python-tools\bin` đã được thêm vào **User PATH**, nên bạn có thể gõ trực tiếp `whisper`, `whisperx`, `rembg`, `auto-editor`, `manimgl`, `rea-video` từ bất kỳ cửa sổ terminal mới nào. Nếu gặp lỗi Execution Policy khi gọi `npm` trong PowerShell, hãy dùng `npm.cmd` và `npx.cmd`.

---

## 1. Công cụ CLI Python / AI (tách venv riêng, hỗ trợ GPU CUDA)

Tất cả lệnh wrapper nằm trong `d:\HINH AI EDIT\python-tools\bin`:

| Repo | Phiên bản | GPU / Trạng thái | Ví dụ lệnh chạy |
|---|---|---|---|
| `openai/whisper` | `20250625` (`torch 2.8.0+cu126`) | CUDA `True` (Quadro T2000) | `whisper input.mp4 --model medium --language vi --device cuda` |
| `m-bain/whisperX` | `3.8.6` (`torch 2.8.0+cu126`) | CUDA `True` (Quadro T2000) | `whisperx input.mp4 --model medium --compute_type float16` |
| `danielgatis/rembg` | `2.0.88` (`onnxruntime-gpu`) | `CUDAExecutionProvider` | `rembg i input.png output.png` |
| `WyattBlue/auto-editor` | `31.11.0` (binary chính thức) | Standalone `.exe` | `auto-editor input.mp4` |
| `3b1b/manim` (`manimgl`) | `1.7.2` | OpenGL | `manimgl scene.py SceneName` |
| `JuneYaooo/rea-video` | `0.1.0` + `[ocr,asr]` | Local OCR + SenseVoice ASR | `rea-video decompose input.mp4` |

### Ghi chú cấu hình thêm (tùy chọn)
- **`whisperX` (phân tách người nói / diarization):** Cần tạo HuggingFace token miễn phí và truyền `--diarize --hf_token <YOUR_HF_TOKEN>`. Với VRAM 4 GB (Quadro T2000), nên dùng model `small` hoặc `medium` kèm `--compute_type float16` hoặc `int8`.
- **`3b1b/manim` (`manimgl`):** Nếu cần render công thức toán LaTeX (`Tex`), cài thêm [MiKTeX](https://miktex.org/download).
- **`rea-video`:** Lần đầu chạy tách nhạc/OCR/ASR sẽ tự tải model cục bộ (~160–220 MB). Nếu muốn kết nối thêm VLM (Gemini / Doubao), cấu hình API key trong file `.env` theo hướng dẫn của `rea-video`.

---

## 2. Ứng dụng Desktop & Hệ thống

| Repo | Phiên bản | Đường dẫn |
|---|---|---|
| `FFmpeg/FFmpeg` | `9.1-essentials_build` | Đã có sẵn trên PATH (`ffmpeg`) |
| `mifi/lossless-cut` | `v3.70.2` (bản chính thức) | `d:\HINH AI EDIT\apps\LosslessCut\LosslessCut.exe` |

---

## 3. Agent Skills (đã đăng ký global vào Antigravity)

Các skill đã được liên kết vào `C:\Users\HPZbookStudio15G7\.gemini\config\skills\`:

- **`heygen-com/hyperframes`** (`d:\HINH AI EDIT\agent-skills\hyperframes`):
  - CLI toàn cục: `hyperframes.cmd --version` (`0.10.14`).
  - Core skills đã đăng ký: `hyperframes`, `hyperframes-cli`, `hyperframes-registry`, `media-use`, `reverse-any-video`, `style-sampling`.
  - Bắt đầu nhanh: `hyperframes.cmd init my-video` → `hyperframes.cmd preview` → `hyperframes.cmd render`.
- **`browser-use/video-use`** (`d:\HINH AI EDIT\agent-skills\video-use`):
  - Virtualenv Python đã cài bằng `uv sync` (`.venv`).
  - **Cần thêm nếu dùng Scribe transcription:** Tạo file `d:\HINH AI EDIT\agent-skills\video-use\.env` chứa:
    ```env
    ELEVENLABS_API_KEY=your_api_key_here
    ```
- **`JuneYaooo/rea-video`** (`d:\HINH AI EDIT\agent-skills\rea-video`):
  - Đã cập nhật skill mới nhất vào `C:\Users\HPZbookStudio15G7\.gemini\config\skills\rea-video` và cài đủ CLI `rea-video`.

---

## 4. Thư viện JS / React & Video Frameworks

Nằm tại `d:\HINH AI EDIT\js-workspaces\`:

- **`web-motion/`** (`d:\HINH AI EDIT\js-workspaces\web-motion`):
  - `gsap` (`3.15.1`), `motion` (`14.14.0`), `lottie-web` (`5.13.0`), `three` (`0.187.0`), `@react-three/fiber` (`9.8.2`), `react`, `react-dom`, `vite`.
- **`remotion/`** (`d:\HINH AI EDIT\js-workspaces\remotion`):
  - `remotion` (`4.0.548`), `@remotion/cli` (`4.0.548`).
  - Chạy CLI: `.\node_modules\.bin\remotion.cmd --help` (hoặc `npx.cmd remotion ...`).
- **`motion-canvas/`** (`d:\HINH AI EDIT\js-workspaces\motion-canvas`):
  - `@motion-canvas/core` (`3.17.2`), `@motion-canvas/2d` (`3.17.2`), `@motion-canvas/vite-plugin` (`3.17.2`), `vite`, `typescript`.

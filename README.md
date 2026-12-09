# YouTube Max

[한국어 설치 안내](#설치) · [English installation guide](#english)

YouTube 영상과 Shorts를 VP9으로 제공되는 최고 해상도와 프레임률로 저장하는 Windows용 Chrome 확장 프로그램입니다. MP4와 MKV 저장, 진행률 표시, 다운로드 취소를 지원합니다.

## 설치

1. [Windows x64 설치 ZIP](https://github.com/Codex-LAB-KR/YouTube-Downloader/releases/latest/download/YouTube-Max-Windows-x64.zip)을 받아 전체 압축을 풉니다.
2. `01_Install.cmd`를 더블클릭합니다. 첫 실행에는 인터넷 연결이 필요합니다. 설치 과정에서 yt-dlp, Deno, FFmpeg의 공식 배포 파일을 받아 SHA-256을 확인하고 연결 프로그램을 등록합니다.
3. Chrome 주소창에 `chrome://extensions`를 입력합니다. **개발자 모드 → 압축해제된 확장 프로그램을 로드합니다**를 누르고 `YouTube-Max/extension` 폴더를 선택합니다.
4. YouTube 영상에서 확장 아이콘을 열고 **VP9 최고 화질로 다운로드**를 누릅니다.

Windows 10/11 x64에서 사용할 수 있습니다. 기본 저장 위치는 Windows 다운로드 폴더 안의 `YouTube Max`입니다. 자세한 안내는 설치 ZIP의 `사용방법.md`에 있습니다.

[릴리스 목록](https://github.com/Codex-LAB-KR/YouTube-Downloader/releases) · [v1.1.0 소스 ZIP](https://github.com/Codex-LAB-KR/YouTube-Downloader/releases/download/v1.1.0/YouTube-Max-Source.zip)

## English

YouTube Max is a Chrome extension for 64-bit Windows 10 and 11. It saves the YouTube video or Short in your current tab at the highest resolution and frame rate YouTube offers in VP9. If the video has a 4K VP9 stream, you can download it in 4K. If it has no VP9 stream, the download stops. Choose MKV (default) or MP4, track progress, or cancel a download from the extension.

### Install and download a video

1. Download the [Windows x64 installer ZIP](https://github.com/Codex-LAB-KR/YouTube-Downloader/releases/latest/download/YouTube-Max-Windows-x64.zip) and extract the entire archive into a folder you plan to keep.
2. Double-click `01_Install.cmd`. The first installation requires internet access to download yt-dlp, Deno, and FFmpeg. The installer verifies their SHA-256 checksums and registers the Windows helper that connects Chrome to these tools.
3. In Chrome, open `chrome://extensions`, turn on **Developer mode**, and click **Load unpacked**. Select the `extension` folder inside the extracted `YouTube-Max` folder.
4. Open a YouTube video or Short, click the YouTube Max extension icon, and select **VP9 최고 화질로 다운로드** (“Download in the highest available VP9 quality”). By default, you’ll find the file in `Downloads/YouTube Max`.

[All releases](https://github.com/Codex-LAB-KR/YouTube-Downloader/releases) · [v1.1.0 project source ZIP](https://github.com/Codex-LAB-KR/YouTube-Downloader/releases/download/v1.1.0/YouTube-Max-Source.zip)

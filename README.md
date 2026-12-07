# MaplePass

글로벌 클래식 메이플스토리(GMS) 전용 Windows WireGuard 분할 터널링 클라이언트입니다.  
게임과 넥슨 런처 트래픽만 개인 WireGuard 서버로 연결하고, 웹 브라우저·메신저·일반 인터넷은 기존 회선을 그대로 유지합니다.

**[최신 버전 다운로드 (Releases)](https://github.com/vuvu5658/maplepass-releases/releases/latest)** · Windows 10 / 11 (64-bit)

---

## 미리보기

<table>
  <tr>
    <td align="center" width="50%">
      <img src="docs/screenshots/home-idle.png" alt="홈 화면 (연결 전)" width="300" />
      <br />
      <sub>홈 · 연결 전</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/screenshots/home-connected.png" alt="홈 화면 (연결됨)" width="300" />
      <br />
      <sub>홈 · 연결됨 (핑 · 국가 · 게임 적용 표시)</sub>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td align="center" width="33%">
      <img src="docs/screenshots/profiles.png" alt="프로필 관리" width="240" />
      <br />
      <sub>프로필 관리 · 국가/핑 캐시</sub>
    </td>
    <td align="center" width="33%">
      <img src="docs/screenshots/details-expanded.png" alt="연결 정보 상세" width="240" />
      <br />
      <sub>연결 정보 · 상세 지표</sub>
    </td>
    <td align="center" width="33%">
      <img src="docs/screenshots/settings.png" alt="앱 설정" width="240" />
      <br />
      <sub>앱 설정 · 자동 연결 및 트레이</sub>
    </td>
  </tr>
</table>

---

## 주요 기능

- **게임 프로세스 전용 분할 터널링** — `MapleStory.exe`와 넥슨 런처 트래픽만 WireGuard 터널로 라우팅하며, 나머지 앱은 로컬 회선으로 유지합니다.
- **간편한 WireGuard 프로필 관리** — `.conf` 파일 드래그 앤 드롭, 파일 불러오기, 클립보드 붙여넣기, 다중 프로필 전환과 이름 변경을 지원합니다.
- **실시간 연결 검증 및 게임 감지** — 연결 직후 출구 국가·IP와 TCP/UDP 핑을 확인하고, 실행 중인 게임/런처의 적용 여부 및 재실행 필요 상태를 표시합니다.
- **자동 복구 및 프로필 전환** — 터널이 끊어지면 자동으로 재연결을 시도하며, 필요 시 예비 프로필로 전환합니다.
- **시스템 트레이 및 자동 시작 옵션** — 실행 시 자동 연결, 트레이로 시작, 패치 다운로드 해외 연결 여부를 전용 설정 화면에서 제어합니다.
- **앱 내 자동 업데이트** — 새 릴리스가 공개되면 SHA-256 무결성 검증 후 원클릭으로 업데이트합니다.

---

## 빠른 시작

1. [Releases](https://github.com/vuvu5658/maplepass-releases/releases/latest)에서 최신 `MaplePass.exe`를 내려받아 압축을 푼 뒤 실행합니다.
2. 개인 WireGuard `.conf` 파일을 창으로 드래그 앤 드롭하거나 **파일 불러오기 / 설정 붙여넣기**로 등록합니다.
3. 중앙 단풍잎 버튼을 눌러 연결한 뒤 글로벌 클래식 메이플스토리를 실행합니다.

---

## 보안 및 개인정보

- **로컬 전용 동작**: 등록한 WireGuard `.conf` 설정은 실행 파일 옆 `profiles/` 폴더에만 저장되며, 외부 서버로 전송되지 않습니다.
- **중계 서버·텔레메트리 없음**: MaplePass는 별도의 공용 VPN 서버를 운영하지 않으며, 사용량 수집이나 추적 기능을 포함하지 않습니다. 연결 대상은 사용자가 직접 등록한 개인 WireGuard 서버뿐입니다.
- **관리자 권한 안내**: 게임 트래픽 분할 터널링을 위한 Wintun 가상 네트워크 어댑터 생성 및 라우팅 설정에 Windows 관리자 권한(UAC)이 필요합니다.

---

## 라이선스

`GPL-3.0-or-later`

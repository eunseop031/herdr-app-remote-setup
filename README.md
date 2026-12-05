# herdr 앱으로 노트북에서 데스크탑 에이전트 돌리기 (Windows)

노트북의 [herdr 앱](https://herdr.dev/)에서 명령을 내리면, 에이전트(Claude Code, Codex 등)는 **데스크탑의 CPU·메모리로** 실행되게 만드는 설정 가이드입니다.

> 이 문서는 **herdr 앱**(`herdr-app` + `herdr-core`, CLI 이름 `hc`) 기준입니다.
> 터미널용 **herdr TUI**(`herdr` 명령, 0.9.x)와는 별개 프로그램이고 머신 목록·에이전트를 공유하지 않습니다. 둘을 섞어 쓰면 헷갈리니 앱만 쓰는 것을 권장합니다.

## 구조

```
 노트북 (herdr 앱)  ──SSH (Tailscale 또는 같은 공유기)──▶  데스크탑 (herdr-core 서버)
   화면 + 입력                                              에이전트가 실제로 실행되는 곳
```

- 데스크탑의 herdr-core가 터미널과 에이전트를 실행합니다. 노트북 앱은 그 화면을 보여 주고 입력을 전달합니다.
- 노트북 앱을 닫거나, 노트북을 덮거나, 와이파이가 끊겨도 **데스크탑의 에이전트는 계속 실행됩니다.**

## 연결 원리 (요약)

1. **데스크탑 SSH 서버**가 22번 포트에서 접속을 기다립니다. (방화벽이 이 포트를 허용해야 함)
2. **Tailscale**로 노트북과 데스크탑이 **같은 사설 네트워크**에 들어가서, 어디서든 서로 **도달**할 수 있게 됩니다. IP를 통일하는 게 아니라 각자 다른 `100.x.x.x` 주소를 받습니다. 같은 계정으로 로그인한 내 기기만 이 네트워크에 들어올 수 있습니다.
3. 데스크탑에 노트북의 **공개키를 명단으로 등록**해 두면, 노트북이 **개인키(출입증)**로 자기가 맞다는 걸 증명하고 비밀번호 없이 들어갑니다. 개인키는 노트북 밖으로 나가지 않습니다. 공개키는 보여 줘도 되지만 개인키가 유출되면 출입증을 도난당한 것과 같습니다.
4. **herdr 앱**은 이 SSH 연결을 타고 데스크탑의 herdr-core에 명령을 보냅니다.

## 준비물

| 기기 | 필요한 것 |
|---|---|
| 데스크탑 (Windows x86_64) | herdr 앱, OpenSSH 서버, (선택) Tailscale, 사용할 에이전트 CLI + 로그인 |
| 노트북 (Windows) | herdr 앱, OpenSSH 클라이언트 (Windows 기본 포함), (선택) Tailscale |

---

## 1. 데스크탑 설정

### 1-1. herdr 앱 설치

```powershell
powershell -c "irm https://releases.herdr.dev/app/install.ps1 | iex"
```

앱을 설치하면 herdr-core도 함께 설치됩니다. 데스크탑에서 쓸 에이전트(예: `claude`)도 **데스크탑에** 설치하고 로그인해 두세요.

### 1-2. OpenSSH 서버 설치 (관리자 PowerShell)

```powershell
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service -Name sshd -StartupType Automatic
```

- **한 번만** 하면 됩니다. `StartupType Automatic` 덕분에 재부팅해도 SSH 서버가 자동으로 켜집니다.

### 1-3. 방화벽 22번 포트 열기 (관리자 PowerShell)

설치 시 자동으로 규칙이 생기지 않는 경우가 있으니 확인 겸 추가합니다.

```powershell
New-NetFirewallRule -Name sshd -DisplayName "OpenSSH Server (22)" -Enabled True -Direction Inbound -Protocol TCP -Action Allow -LocalPort 22 -ErrorAction SilentlyContinue
```

### 1-4. 절전 끄기

설정 → 시스템 → 전원 및 절전 → 절전 모드 **"안 함"**.
데스크탑이 절전에 들어가면 에이전트도 멈춥니다.

---

## 2. Tailscale (선택: 집 밖에서도 접속하려면)

[Tailscale](https://tailscale.com/download)은 여러 기기를 나만의 사설 네트워크로 묶어 주는 무료 VPN입니다.

1. 데스크탑과 노트북에 설치하고 **같은 계정**으로 로그인합니다.
2. 각 기기에 `100.x.x.x` 주소가 생깁니다. 데스크탑 주소는 데스크탑에서 확인합니다.
   ```powershell
   tailscale ip -4
   ```
3. 이제 카페·학교·핫스팟 어디서든 이 주소로 데스크탑에 접속할 수 있습니다. 포트포워딩은 필요 없고, SSH 포트가 인터넷에 노출되지도 않습니다.

같은 공유기(집 Wi-Fi)에서만 쓴다면 건너뛰고 데스크탑의 내부 IP(`ipconfig`로 확인)를 쓰면 됩니다.

---

## 3. 노트북 설정

### 3-1. herdr 앱 설치

```powershell
powershell -c "irm https://releases.herdr.dev/app/install.ps1 | iex"
```

### 3-2. SSH 키 만들기

```powershell
ssh-keygen -t ed25519
```

질문이 나오면 모두 Enter를 누르면 됩니다. 그다음 **공개키**를 출력합니다.

```powershell
Get-Content $env:USERPROFILE\.ssh\id_ed25519.pub
```

> ⚠️ **공개키와 개인키를 헷갈리지 마세요.**
> - 공개키 (`id_ed25519.pub`): `ssh-ed25519 AAAAC3Nza... 사용자@노트북` 형태의 **짧은 한 줄**입니다. 데스크탑에 등록하는 것은 이 키입니다.
> - 개인키 (`id_ed25519`, 확장자 없음): `-----BEGIN OPENSSH PRIVATE KEY-----`로 시작하는 **여러 줄**입니다. 절대 다른 곳에 붙여넣거나 공유하면 안 됩니다. 실수로 공유했다면 키를 지우고 새로 만드세요.

### 3-3. 데스크탑에 공개키 등록 (데스크탑의 관리자 PowerShell)

데스크탑 계정이 **관리자 그룹**이면 (보통 그렇습니다) Windows SSH 서버는 `~/.ssh/authorized_keys`가 아니라 아래 파일을 읽습니다.

```powershell
$key = "ssh-ed25519 AAAA...노트북 공개키 한 줄 전체..."
$file = "C:\ProgramData\ssh\administrators_authorized_keys"
Add-Content -Path $file -Value $key -Encoding ascii
icacls.exe $file /inheritance:r /grant "Administrators:F" /grant "SYSTEM:F"
Restart-Service sshd
```

- `icacls` 줄은 **필수**입니다. 파일 권한이 관리자와 SYSTEM으로 제한되지 않으면 SSH 서버가 키를 무시하고 비밀번호를 묻습니다.
- 데스크탑 계정이 관리자가 아니라면 `C:\Users\<데스크탑사용자>\.ssh\authorized_keys`에 공개키를 넣으면 됩니다.

### 3-4. SSH 별칭 등록 (노트북)

`C:\Users\<노트북사용자>\.ssh\config` 파일(확장자 없음)에 추가합니다.

```
Host desk
    HostName 100.x.x.x          # 데스크탑의 Tailscale IP 또는 내부 IP
    User <데스크탑사용자명>
```

### 3-5. 접속 테스트 (노트북)

```powershell
ssh desk
```

- 처음 접속할 때 `Are you sure you want to continue connecting?`이 나오면 `yes`를 입력합니다.
- **비밀번호를 묻지 않고** 데스크탑 프롬프트가 나오면 성공입니다. `exit`로 빠져나옵니다.

**앱에서 머신을 추가하기 전에 반드시 이 단계가 성공해야 합니다.**

---

## 4. herdr 앱에서 데스크탑 추가 (노트북)

### 방법 A: 앱 화면에서

1. 노트북에서 herdr 앱을 엽니다.
2. **Add machine**을 선택합니다.
3. 대상에 `desk`(3-4에서 만든 SSH 별칭)를 입력합니다. `사용자@100.x.x.x` 형태로 직접 입력해도 됩니다.
4. 추가되면 사이드바에 데스크탑이 나타납니다.

### 방법 B: 명령어로

```powershell
& "$env:LOCALAPPDATA\Programs\herdr-core\herdr-core.exe" machine add desk --name desk
```

- 대상에는 `desk`처럼 `~/.ssh/config`의 Host, `user@ip`, `user@ip:port`를 쓸 수 있습니다.
- 데스크탑에 herdr-core가 없거나 너무 오래된 버전이면 복사할지 물어봅니다.

### 확인

```powershell
& "$env:LOCALAPPDATA\Programs\herdr-core\herdr-core.exe" machine ls
```

> 💡 터미널에서 `herdr machine status`를 실행하면 `No saved SSH machines`가 나올 수 있습니다. 이건 **TUI용 `herdr`** 명령이라 앱에서 추가한 머신을 모르기 때문입니다. 앱의 머신 목록은 위의 `herdr-core.exe machine ls`로 확인하세요.

---

## 5. 사용하기

- 사이드바에서 **데스크탑 머신(또는 그 아래 공간)을 선택한 뒤** 탭 바의 `+`로 에이전트나 터미널을 실행합니다. 데스크탑 자원으로 실행됩니다.
  - 노트북(로컬) 쪽을 선택한 상태에서 실행하면 노트북에서 돌아가니 주의하세요.
  - 확인하려면 그 터미널에서 `hostname`을 입력해 보세요. 데스크탑 이름이 나오면 데스크탑에서 실행 중입니다.
- 명령어로 실행할 수도 있습니다.
  ```powershell
  & "$env:LOCALAPPDATA\Programs\herdr-core\herdr-core.exe" run --on desk --bg claude
  ```

### 노트북을 닫으면?

| 상황 | 데스크탑 에이전트 |
|---|---|
| 노트북 앱 창 닫기 / 앱 종료 | ✅ 계속 실행 |
| 노트북 덮기, 끄기, 와이파이 끊김 | ✅ 계속 실행 (다시 연결되면 그대로 이어서 보임) |
| 데스크탑 절전 | ⏸ 멈춤 |
| 데스크탑 재부팅 / herdr-core 종료 | ❌ 종료됨 (터미널은 같은 폴더의 셸로 다시 열리지만 에이전트는 자동으로 재개되지 않음) |

사용 예: 노트북으로 에이전트에게 작업을 지시한 뒤 앱을 닫고 외출하고, 나중에 앱을 다시 열어 결과를 확인합니다.

### 재부팅 후 다시 할 일

- SSH 서버와 Tailscale은 자동으로 켜지므로 **다시 설정할 것이 없습니다.**
- 데스크탑이 꺼져 있으면 당연히 접속할 수 없습니다. 원격으로 켜야 한다면 Wake-on-LAN 같은 별도 설정이 필요합니다.

---

## 문제 해결

| 증상 | 원인 / 해결 |
|---|---|
| `ssh desk`가 시간 초과로 실패 | 방화벽 22번 포트가 막혀 있음 → 1-3 실행. Tailscale을 쓴다면 두 기기 모두 로그인되어 있는지 확인 (`tailscale status`) |
| `ssh desk`에서 비밀번호를 물어봄 | 관리자 계정인데 `~/.ssh/authorized_keys`에 넣었거나, `administrators_authorized_keys` 권한 설정(`icacls`)을 빠뜨림 → 3-3 다시 실행 |
| `Permission denied (publickey)` | 개인키를 등록했거나 공개키 앞의 `ssh-ed25519 ` 부분이 빠짐 → 공개키 한 줄 전체를 등록 |
| `herdr machine status`에 머신이 안 보임 | TUI용 명령이라 그렇습니다 → `herdr-core.exe machine ls` 사용 |
| 앱에서 데스크탑이 흐리게 보이고 입력이 안 됨 | 연결이 끊긴 상태 → 데스크탑이 켜져 있는지, `ssh desk`가 되는지 확인 |

## 참고

- herdr 홈페이지: https://herdr.dev/
- herdr 앱 소스: https://github.com/herdrdev/herdr-app
- Windows OpenSSH 키 인증: https://learn.microsoft.com/windows-server/administration/openssh/openssh_keymanagement
- Tailscale: https://tailscale.com/

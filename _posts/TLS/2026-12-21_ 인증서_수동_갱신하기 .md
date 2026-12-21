---
title: "카페24 웹호스팅에서 Let's Encrypt 인증서 수동 갱신하기"
date: 2026-12-21
categories: [tls, Cafe24]
tags: ["Let's Encrypt", SSL, TLS, ACME, Posh-ACME, DNS-01, PowerShell, 카페24, 인증서 갱신]
excerpt: "카페24 공유 호스팅에서 Posh-ACME와 DNS-01 방식으로 Let's Encrypt 인증서를 처음 발급하고 갱신하는 방법을, SSL/TLS 동작 원리와 실제로 겪은 문제 해결까지 함께 정리했습니다."
---


# 카페24 웹호스팅에서 Let's Encrypt 인증서 수동 갱신하기 (Posh-ACME, DNS-01)

2026-12-21

## 들어가며

회사 홈페이지의 Let's Encrypt 인증서를 2026년 12월 21일에 갱신했고, 새 인증서의 만료일은 2027년 3월 21일입니다. 기존 인증서는 2027년 1월 18일에 만료될 예정이었습니다.

홈페이지는 카페24 웹호스팅에서 운영하고, 도메인 네임서버도 카페24를 씁니다. 공유 호스팅이라 서버에 인증서 자동 갱신 프로그램(certbot 등)을 설치할 수 없습니다. 그래서 내 PC(Windows)에서 PowerShell 모듈 Posh-ACME로 인증서를 받고, 카페24의 외부인증서 관리 화면에 직접 등록하는 방식을 씁니다.

이 글은 앞부분에서 원리(이론)를, 뒷부분에서 실제 절차(실습)를 다룹니다. 실습 1은 인증서를 처음 발급해 카페24에 등록하는 방법이고, 실습 2~5는 실제로 갱신하면서 입력한 명령과 막혔던 부분입니다. 도메인은 example.com으로 바꿔 적었으니 자기 도메인으로 바꿔 입력하세요.

## 이론 1. SSL/TLS 인증서와 Let's Encrypt

SSL/TLS 인증서는 "이 서버가 정말 example.com이 맞다"는 것을 브라우저에 증명하는 전자 신분증입니다. 브라우저의 자물쇠 표시와 https 암호화가 이 인증서를 바탕으로 동작합니다.

인증서는 세 가지 파일로 구성됩니다.

| 파일 | 내용 | 공개 여부 |
| --- | --- | --- |
| cert.cer | 내 도메인용 인증서 (서버 인증서) | 공개 |
| chain.cer | 내 인증서를 보증하는 중간 인증기관 인증서 | 공개 |
| fullchain.cer | cert.cer + chain.cer를 합친 것 | 공개 |
| cert.key | 개인키. 인증서와 짝을 이루는 비밀 열쇠 | 절대 비공개 |

Let's Encrypt는 무료 인증기관입니다. 대신 인증서 유효기간이 90일로 짧아서, 보통 만료 30일 전쯤 갱신합니다. 사람이 신청서를 쓰는 대신 ACME라는 표준 프로토콜(RFC 8555)로 프로그램이 자동으로 신청하고 발급받습니다.

ACME에서 인증기관이 확인하는 것은 단 하나, "신청자가 이 도메인을 실제로 제어하는가"입니다. 이를 확인하는 시험을 챌린지(challenge)라고 부릅니다.

## 이론 2. SSL/TLS는 어떻게 동작하나

TLS는 브라우저와 서버 사이의 통신을 암호화하고, 접속한 서버가 진짜 example.com인지 확인하는 프로토콜입니다. SSL은 TLS의 옛 이름이고, 지금 쓰이는 버전은 TLS 1.2와 1.3입니다.

TLS가 지키는 것은 세 가지입니다.

- **기밀성**: 중간에서 엿봐도 내용을 읽을 수 없습니다.
- **무결성**: 중간에서 내용을 바꾸면 바로 드러납니다.
- **인증**: 상대 서버가 그 도메인의 진짜 주인인지 인증서로 확인합니다.

### 두 종류의 암호를 섞어 쓴다

| 구분 | 비대칭키(공개키) 암호 | 대칭키 암호 |
| --- | --- | --- |
| 열쇠 | 공개키와 개인키 한 쌍. 개인키로 한 서명은 공개키로 확인할 수 있음 | 양쪽이 같은 열쇠 하나를 나눠 가짐 |
| 속도 | 느림 | 빠름 |
| TLS에서 하는 일 | 서버 확인(서명), 세션 키 합의 | 실제 웹페이지 데이터 암호화 (AES-GCM, ChaCha20 등) |

TLS는 처음 연결할 때만 비대칭키 방식으로 서버를 확인하고 세션 키를 합의합니다. 그다음 실제 데이터는 빠른 대칭키로 암호화합니다. 이 첫 과정을 핸드셰이크라고 합니다.

### 핸드셰이크 (TLS 1.3)

브라우저가 https 주소에 접속하면 아래 순서로 메시지를 주고받습니다. TLS 1.3에서는 한 번 왕복으로 끝납니다.

![TLS 1.3 핸드셰이크: 한 번 왕복으로 세션 키를 합의하고 서버를 확인합니다](/assets/img/TLS/tls13-handshake.png)

서버는 개인키로 만든 서명(CertificateVerify)으로 자기가 인증서의 주인임을 증명하고, 브라우저는 인증서가 확인된 뒤에야 데이터를 주고받습니다.

세션 키는 ECDHE 방식으로 양쪽이 각자 계산하므로 네트워크로 전달되지 않습니다. 연결마다 새로 만들기 때문에, 나중에 개인키가 유출되더라도 이미 지난 통신은 풀 수 없습니다. 이를 전방 보안(forward secrecy)이라고 합니다.

### 브라우저가 인증서를 믿는 이유: 신뢰 체인

브라우저와 OS에는 믿을 수 있는 루트 인증기관 목록이 처음부터 들어 있습니다. 서버 인증서는 루트가 직접 서명하지 않고, 중간 인증서를 거쳐 루트까지 이어집니다.

1. 서버 인증서(`cert.cer`): example.com, www.example.com용. 중간 인증서가 서명합니다.
2. 중간 인증서(`chain.cer`): 기존 인증서에서는 Let's Encrypt의 YR1이었습니다. 루트가 서명합니다.
3. 루트 인증서: 브라우저와 OS에 내장되어 있습니다.

브라우저는 아래 네 가지를 모두 확인하고, 하나라도 어긋나면 경고 화면을 띄웁니다.

- 서명이 루트까지 끊김 없이 이어지는가
- 접속한 주소가 인증서의 도메인 목록(SAN)에 있는가
- 오늘 날짜가 유효기간 안인가
- 폐기된 인증서가 아닌가

이 원리에서 실무 규칙 세 가지가 나옵니다.

- 카페24에 `chain.cer`를 빠뜨리면 서버가 중간 인증서를 보내지 못해, 일부 기기에서 인증서 오류가 납니다.
- 인증서에 example.com과 www.example.com을 모두 넣어야 두 주소 모두 경고 없이 열립니다.
- `cert.key`가 유출되면 누구나 이 사이트를 사칭할 수 있습니다. 개인키는 공개하지 않고, 유출되면 인증서를 폐기하고 재발급합니다.

## 이론 3. HTTP-01과 DNS-01 챌린지

카페24 공유 호스팅에서는 DNS-01 챌린지가 가장 다루기 쉽습니다. 서버에 아무것도 설치하지 않고, DNS 레코드 두 개만 바꾸면 되기 때문입니다.

| 방식 | 증명 방법 | 장점 | 단점 |
| --- | --- | --- | --- |
| HTTP-01 | 웹서버의 `/.well-known/acme-challenge/` 경로에 지정된 파일을 올려 둠 | 가장 흔하고 자동화가 쉬움 | 발급 프로그램이 웹서버에 파일을 올릴 수 있어야 함. 와일드카드 불가 |
| DNS-01 | 도메인 DNS에 `_acme-challenge` TXT 레코드로 지정된 값을 올려 둠 | 웹서버와 무관하게 어느 PC에서나 발급 가능. 와일드카드 가능 | DNS를 바꿔야 함. API가 없으면 사람이 직접 입력 |

DNS-01은 이런 순서로 진행됩니다.

1. 내 PC의 ACME 클라이언트(Posh-ACME)가 Let's Encrypt에 example.com, www.example.com 인증서를 주문합니다.
2. Let's Encrypt가 도메인마다 무작위 토큰을 줍니다. 클라이언트는 이 토큰과 내 계정 키로 TXT 값을 계산해 화면에 보여 줍니다.
3. 사람이 그 값을 카페24 DNS의 `_acme-challenge.example.com`, `_acme-challenge.www.example.com` TXT 레코드에 입력합니다.
4. 클라이언트에 "준비됐다"고 알리면, Let's Encrypt가 여러 지역에서 해당 도메인의 권한 있는 네임서버에 TXT를 조회합니다.
5. 값이 맞으면 도메인 소유가 증명되고, 인증서가 발급됩니다.

검증 실패에는 제한이 있습니다. Let's Encrypt는 같은 계정·같은 도메인에서 1시간에 5번 검증에 실패하면 한동안 발급을 막습니다. 그래서 4단계에서 "준비됐다"고 알리기 전에, 네임서버에 값이 제대로 올라갔는지 직접 조회해 보는 습관이 중요합니다.

## 이론 4. Posh-ACME의 갱신 방식

Posh-ACME는 처음 발급할 때의 설정(도메인, 챌린지 플러그인, 계정)을 주문(order) 단위로 PC에 저장해 둡니다. 그래서 갱신할 때는 `Submit-Renewal` 한 줄로 같은 설정을 다시 씁니다. 저장 위치는 `%LOCALAPPDATA%\Posh-ACME\LE_PROD\<계정 번호>\<도메인>\`이고, 새 인증서 파일도 이 폴더에 덮어써집니다.

갱신 동작에 영향을 주는 규칙은 세 가지입니다.

- **갱신 권장 시점**: 권장 시점 전에는 `Submit-Renewal`이 아무것도 하지 않습니다. 일찍 갱신하려면 `-Force`를 붙입니다.
- **수동(Manual) DNS 플러그인은 기본으로 건너뜀**: Manual 플러그인은 사람이 TXT 값을 입력할 때까지 기다려야 합니다. 예약 작업 같은 무인 실행이 멈추지 않도록, Posh-ACME는 이 주문의 갱신을 기본으로 건너뜁니다. 사람이 직접 실행할 때는 `-NoSkipManualDns`를 붙여야 합니다.
- **ARI(ACME Renewal Information)**: 인증기관이 "이 인증서는 언제 갱신하는 게 좋다"는 권장 기간을 알려 주는 표준 기능입니다. 인증기관이 인증서를 예정보다 일찍 폐기해야 할 때는 권장 기간을 앞당겨서 즉시 갱신을 요청할 수 있습니다. Posh-ACME는 이 값을 받아 "AS SOON AS POSSIBLE" 경고로 보여 줍니다.

카페24는 Let's Encrypt 자동 연동이 아니라 "외부인증서" 방식이므로, PC에서 발급이 끝나도 사이트에는 그대로 옛 인증서가 남아 있습니다. 새 파일을 카페24에 등록하고 카페24가 설치해야(최대 3영업일) 비로소 사이트에 반영됩니다. 이 때문에 만료 약 30일 전에 갱신을 시작합니다.

## 실습 1. 처음 발급하고 카페24에 등록하기 (신규)

처음 한 번은 Posh-ACME 설치, Let's Encrypt 계정 만들기, 카페24 외부인증서 신규 등록까지 해야 합니다. 그다음부터는 실습 2~5의 갱신 절차만 반복합니다.

### 1) Posh-ACME 설치

```powershell
Install-Module -Name Posh-ACME -Scope CurrentUser
Import-Module Posh-ACME
```

관리자 권한 없이 현재 사용자 계정에만 설치됩니다. PowerShell 갤러리를 신뢰할지 물으면 `Y`를 입력합니다.

### 2) 스테이징 서버로 먼저 연습 (권장)

Let's Encrypt는 테스트용 스테이징 서버를 따로 운영합니다. 스테이징 인증서는 브라우저가 믿지 않지만 발급 제한이 넉넉해서, DNS 입력을 연습하기에 알맞습니다.

```powershell
Set-PAServer LE_STAGE
```

연습이 끝나면 실제 서버로 바꾼 뒤 3단계부터 다시 진행합니다.

```powershell
Set-PAServer LE_PROD
```

### 3) 인증서 주문

```powershell
New-PACertificate 'example.com','www.example.com' -AcceptTOS -Contact 'admin@example.com' -CertKeyLength 2048
```

- 첫 번째 도메인이 주문 이름이 됩니다. 계정이 없으면 이 명령이 계정도 함께 만듭니다.
- `-AcceptTOS`는 Let's Encrypt 이용약관 동의이고, `-Contact`는 계정 연락처 이메일입니다.
- `-CertKeyLength 2048`은 RSA 2048비트 키를 만듭니다. 지정하지 않으면 Posh-ACME 기본값을 따르므로, 호환성이 가장 넓은 RSA 2048을 명시했습니다.
- `-Plugin`을 지정하지 않으면 수동(Manual) DNS 방식으로 진행됩니다.

### 4) DNS TXT 레코드 추가와 검증

명령을 실행하면 TXT 값 두 개가 나오고 키 입력을 기다립니다. 처음에는 레코드가 없으므로 카페24 **DNS 관리 > TXT(SPF) 관리**에서 새로 추가합니다.

| 호스트(이름) | 값 |
| --- | --- |
| `_acme-challenge` | example.com용으로 표시된 값 |
| `_acme-challenge.www` | www.example.com용으로 표시된 값 |

호스트 칸 뒤에 도메인이 자동으로 붙는 화면이면 위처럼 앞부분만 입력합니다. 값이 반영됐는지 확인하는 방법은 실습 4, 키가 먹지 않을 때의 대처는 실습 3과 같습니다. 반영을 확인한 뒤에 키를 눌러야 검증 실패 횟수를 낭비하지 않습니다.

### 5) 발급된 파일 확인

```powershell
Get-PACertificate | Format-List CertFile, ChainFile, FullChainFile, KeyFile
```

파일은 `%LOCALAPPDATA%\Posh-ACME\LE_PROD\<계정 번호>\example.com\` 폴더에 저장됩니다. `cert.key`는 이 PC 밖으로 함부로 옮기지 않습니다.

### 6) 카페24 외부인증서 신규 등록

1. 카페24 **나의서비스관리 > 인증서 관리 > 외부인증서 관리**로 이동합니다. 메뉴 이름은 카페24 화면 개편에 따라 다를 수 있습니다.
2. 신규 등록을 선택하고 인증서를 적용할 도메인을 고릅니다.
3. 인증서·체인·개인키 칸에 파일 내용을 붙여넣습니다. 칸 구성은 실습 5와 같습니다.
4. 카페24가 설치를 마치면(최대 3영업일) 완료 메일이 옵니다. 상품에 따라 외부인증서 설치 조건이나 비용이 다를 수 있으니 신청 화면의 안내를 확인합니다.

### 7) http 접속을 https로 이동

인증서 설치가 끝나면 웹 루트의 `.htaccess`에 아래 설정을 넣어 http 접속을 https로 보냅니다. 카페24처럼 앞단에 프록시가 있는 환경을 고려해 `X-Forwarded-Proto`도 확인합니다.

```apache
RewriteEngine On
RewriteCond %{SERVER_PORT} ^80$
RewriteCond %{HTTP:X-Forwarded-Proto} !^https$ [NC]
RewriteRule ^ https://%{HTTP_HOST}%{REQUEST_URI} [R=301,L]
```

인증서 설치 전에 넣으면 방문자가 경고 화면을 보게 되므로, 설치 완료를 확인한 뒤 적용합니다.

### 8) 갱신 알림 예약

만료 약 30일 전으로 달력이나 작업 스케줄러에 알림을 등록해 둡니다. 이후 갱신은 실습 2~5를 따릅니다.

## 실습 2. 갱신 전 인증서 상태 점검

갱신 전에 PC에 저장된 인증서와 실제 사이트에 적용된 인증서를 따로 확인했습니다. 둘은 같을 수도 있고 다를 수도 있습니다.

PC에 저장된 인증서:

```powershell
Import-Module Posh-ACME
Get-PACertificate | Select-Object AllSANs, NotAfter
```

실제 사이트에 적용된 인증서 (TLS로 접속해 인증서를 받아옴):

```powershell
foreach ($h in 'www.example.com','example.com') {
  $tcp = New-Object Net.Sockets.TcpClient($h, 443)
  $ssl = New-Object Net.Security.SslStream($tcp.GetStream(), $false, ({ $true }))
  $ssl.AuthenticateAsClient($h)
  $c = New-Object Security.Cryptography.X509Certificates.X509Certificate2($ssl.RemoteCertificate)
  "$h | Issuer=$($c.Issuer) | NotAfter=$($c.NotAfter)"
  $ssl.Dispose(); $tcp.Close()
}
```

갱신 전(12월 21일 아침)에는 두 곳 모두 2027-01-18 12:18 만료였고, 발급자는 Let's Encrypt였습니다. 만료까지 28일로, 카페24 설치 기간을 고려하면 바로 갱신을 시작해야 하는 시점이었습니다.

## 실습 3. Submit-Renewal 실행과 경고 해결

처음 `Submit-Renewal`을 실행하자 갱신은 되지 않고 경고 두 줄만 나왔습니다.

```text
경고: The ACME Server has indicated this order's certificate should be renewed AS SOON AS POSSIBLE.
경고: Skipping renewal for order 'example.com' due to Manual DNS plugin. Use -NoSkipManualDns ...
```

- 첫째 줄은 ARI 신호입니다. 인증기관이 즉시 갱신을 권했다는 뜻이라, 만료일보다 먼저 폐기될 가능성까지 생각해 당일 갱신을 진행했습니다. 정확한 사유는 확인하지 않았습니다.
- 둘째 줄은 수동 DNS 플러그인이라 건너뛰었다는 뜻입니다. 옵션을 붙여 다시 실행해서 해결했습니다. 서버가 이미 즉시 갱신을 권한 상태라 `-Force`는 필요 없었습니다.

```powershell
Submit-Renewal -NoSkipManualDns
```

그러면 도메인별 TXT 값 두 개가 출력되고, `Press any key to continue.`에서 입력을 기다립니다. 여기서 키를 눌러도 반응이 없는 문제를 겪었습니다. 흔한 원인과 대처는 다음과 같습니다.

| 증상 | 원인 | 대처 |
| --- | --- | --- |
| 창 제목이 "선택"으로 시작 | 콘솔 빠른 편집 모드에서 마우스 클릭으로 텍스트 선택이 시작되어 실행이 일시 정지됨 | Esc 후 Enter |
| 키 입력이 다른 창으로 감 | PowerShell 창이 활성 상태가 아님 | 제목 표시줄을 클릭한 뒤 Enter |
| ISE나 VS Code 터미널에서 실행 | 키 한 번 입력을 기다리는 기능이 제대로 동작하지 않을 수 있음 | 일반 Windows PowerShell이나 Windows Terminal에서 실행 |

키를 누르기 전에는 검증 요청이 Let's Encrypt로 가지 않습니다. 그래서 이 단계에서 Ctrl+C로 중단하고 다시 실행해도 검증 실패 횟수에 들어가지 않습니다. 다시 실행하면 TXT 값이 바뀔 수 있으니 카페24에 넣은 값과 다시 비교합니다.

## 실습 4. 카페24 DNS TXT 교체와 반영 확인

카페24에서는 TXT 레코드 두 개의 값을 새 값으로 바꾸면 됩니다. 메뉴 위치는 아래와 같습니다.

1. cafe24.com 로그인 → **나의서비스관리**
2. **도메인 관리** → example.com의 **DNS 관리**
3. **TXT(SPF) 관리** 탭에서 `_acme-challenge.example.com`, `_acme-challenge.www.example.com` 레코드를 각각 **수정**

입력할 때 주의할 점은 세 가지입니다.

- 값 앞뒤에 공백이나 따옴표를 넣지 않습니다.
- 두 도메인의 값이 서로 바뀌지 않게, PowerShell 화면에서 어느 값이 어느 도메인 것인지 확인합니다.
- 예전 값을 남겨 두지 말고 교체합니다. 레코드가 하나씩만 있어야 확인하기 쉽습니다.

저장 후에는 키를 누르기 전에 네임서버에 직접 조회해 값이 올라갔는지 확인했습니다.

```powershell
Resolve-DnsName _acme-challenge.example.com -Type TXT -Server ns1.cafe24.com
Resolve-DnsName _acme-challenge.www.example.com -Type TXT -Server ns1.cafe24.com
```

카페24 도메인의 권한 있는 네임서버는 `ns1.cafe24.com`, `ns2.cafe24.com`, `ns1.cafe24.co.kr`, `ns2.cafe24.co.kr` 네 대입니다. Let's Encrypt는 이 중 아무 곳에나 물어볼 수 있으므로 네 대 모두 같은 값을 돌려주는지 확인했고, 모두 새 값으로 응답했습니다.

```powershell
$ns = (Resolve-DnsName example.com -Type NS | Where-Object Type -eq 'NS').NameHost
foreach ($s in $ns) {
  foreach ($n in '_acme-challenge.example.com','_acme-challenge.www.example.com') {
    $r = Resolve-DnsName $n -Type TXT -Server $s -DnsOnly | Where-Object Type -eq 'TXT'
    "$s | $n | $($r.Strings -join ',')"
  }
}
```

값이 PowerShell 화면의 값과 같은지 확인한 다음 키를 눌렀고, 검증을 통과해 새 인증서가 발급됐습니다.

## 실습 5. 카페24 외부인증서 재등록과 사이트 반영

발급 직후 다시 확인해 보니 PC와 실제 사이트의 인증서가 달랐습니다. 정상입니다. PC에서 발급만 했을 뿐 카페24에는 아직 등록하지 않았기 때문입니다.

| 위치 | 발급일 | 만료일 |
| --- | --- | --- |
| 내 PC (Posh-ACME) | 2026-12-21 | 2027-03-21 |
| 실제 사이트 (www.example.com, example.com) | 2026-10-20 | 2027-01-18 |

사이트에 반영하려면 새 파일을 카페24에 다시 등록합니다.

1. 카페24 **나의서비스관리 > 인증서 관리 > 외부인증서 관리**로 이동합니다.
2. 각 파일을 메모장으로 열어 `-----BEGIN ...-----`부터 `-----END ...-----`까지 전체를 붙여넣습니다.
    - 인증서 칸 ← `cert.cer`
    - 체인 인증서 칸 ← `chain.cer` (체인 칸이 없으면 인증서 칸에 `fullchain.cer`)
    - 개인키 칸 ← `cert.key`
    - 개인키 비밀번호 칸은 비워 둡니다.
3. 카페24가 설치를 마치면(최대 3영업일) 완료 메일이 옵니다. 그동안은 기존 인증서가 계속 쓰입니다.
4. 완료 메일을 받으면 실습 2의 확인 명령으로 사이트 만료일이 2027-03-21로 바뀌었는지 확인합니다.

개인키 내용은 메신저, 메일, 블로그, AI 채팅 등 어디에도 붙여넣지 않습니다. 카페24 등록 칸에만 넣습니다.

이 글을 쓰는 시점(2026-12-21)에는 카페24 등록과 설치 확인이 아직 남아 있습니다.

## 다음 갱신 체크리스트

다음 갱신은 새 만료일(2027-03-21) 약 30일 전인 2027-02-19에 시작합니다. 이 날짜로 알림도 예약해 두었습니다.

- [ ] 일반 Windows PowerShell 창에서 `Import-Module Posh-ACME` 후 `Submit-Renewal -NoSkipManualDns` 실행 (갱신 대상이 아니라고 하면 `-Force` 추가)
- [ ] 카페24 DNS 관리 > TXT(SPF) 관리에서 `_acme-challenge` 두 레코드를 새 값으로 수정
- [ ] 네임서버 네 대에서 새 값이 보이는지 `Resolve-DnsName`으로 확인한 뒤 키를 눌러 검증
- [ ] 새 `cert.cer` / `chain.cer` / `cert.key`를 카페24 외부인증서 관리에 재등록
- [ ] 설치 완료 후 사이트 인증서 만료일 확인
- [ ] 그다음 갱신 알림을 새 만료일 30일 전으로 예약

90일마다 사람이 DNS를 고치는 방식이라 실수할 여지가 남아 있습니다. 카페24가 도메인 DNS API를 제공하거나 DNS를 API 지원 업체로 옮기면 발급 단계는 자동화할 수 있습니다. 카페24 등록 단계는 여전히 사람이 해야 합니다.

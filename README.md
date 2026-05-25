# 📦 스마트 물류창고 IoT 제어 시스템 (Smart Logistics Warehouse IoT Control System)

본 프로젝트는 **TwinCAT PLC**, **C# Windows Forms (HMI)** 및 **Python Flask 웹 서버**를 연동하여 물류창고의 환경 상태(온도, 습도, 진동, 기압)를 실시간으로 모니터링하고 제어하는 **스마트 IoT 물류창고 시스템**입니다. 

대학(폴리텍) 1학년 2학기 'IOT 장비제어' 기말 과제로 개발되었으며, 산업용 자동화 제어 기기(PLC)와 최신 웹 대시보드 환경 간의 상호 통신을 구현하는 것을 목표로 합니다.

---

## 🛠️ 시스템 아키텍처 (Architecture)

시스템은 아래와 같은 구조로 실시간 데이터를 주고받으며 작동합니다.

```mermaid
graph TD
    subgraph PLC Runtime [TwinCAT PLC Runtime]
        PLC[TwinCAT PLC]
        Sensors[센서 변수: 온/습도, 진동, 기압]
        Lamps[출력 변수: 램프 제어]
        Buttons[입력 변수: 모드/전원 버튼]
        PLC <--> Sensors
        PLC <--> Lamps
        PLC <--> Buttons
    end

    subgraph Desktop App [C# Windows Forms HMI]
        HMI[flaskConnect.exe]
        Ads[TwinCAT ADS Client]
        HttpC[HttpClient]
        Chart[실시간 온도 차트 그리기]
        
        HMI <--> Ads
        HMI <--> HttpC
    end

    subgraph Web Server [Flask Web Server]
        Flask[app.py]
        DB[(items.json)]
        Logs[(logs.txt)]
        
        Flask <--> DB
        Flask <--> Logs
    end

    subgraph Web Clients [Web Dashboards]
        UserDash[사용자 대시보드]
        AdminDash[관리자 대시보드]
    end

    %% 연결 관계
    Ads <--> |ADS 통신| PLC
    HttpC <--> |HTTP / JSON API| Flask
    Flask <--> |HTTP / HTML / JSON| UserDash
    Flask <--> |HTTP / HTML / JSON| AdminDash
```

---

## 💻 주요 구성 요소 (Components)

### 1. Python Flask 웹 서버 (`MAIN_flask1`)
창고 내 적재할 물품의 예약 및 반출 관리와 실시간 모니터링, 경보 시뮬레이션을 담당하는 중앙 서버입니다.
* **사용자 기능 (User Web):**
  * 사용자 로그인 및 대시보드 조회
  * 보관 창고 타입(일반/냉장/냉동) 선택 후 물품 보관 예약 요청 (`pending`)
  * 보관 중인 내 물품 반출 요청
  * 개인 활동 및 예약 로그 확인
* **관리자 기능 (Admin Web):**
  * 전체 창고의 적재율 및 온도/습도 실시간 모니터링
  * 사용자 물품 보관 및 반출 요청의 승인/거부 기능
  * 강제 스프링클러 가동, 비상 전원 제어, 이벤트 정상화 요청
  * 화재, 진동(지진), 기압 저하, 정전 등의 비상 이벤트 시뮬레이션
* **데이터 관리:**
  * 승인된 보관 물품 정보는 `items.json` 파일에 JSON 형태로 영구 저장 및 로드
  * 시스템에서 발생한 이벤트 및 사용자 작업 내역은 `logs.txt` 파일에 기록

### 2. C# Windows Forms HMI (`flaskConnect`)
현장 PC 또는 HMI 단말기 역할을 수행하며 PLC 하드웨어와 Flask 웹 서버 사이의 데이터 브릿지(Bridge) 역할을 수행합니다.
* **TwinCAT ADS 통신:**
  * 로컬 TwinCAT PLC의 GVL(Global Variable List) 변수에 액세스하여 센서 데이터를 200ms 주기로 폴링
  * 물리 버튼(`DI0~DI3`) 입력에 따라 시스템 전원 제어 및 동작 모드(일반/냉장/냉동) 전환
  * 시스템 알람 상태 및 통신 상태를 물리 램프(`Lamp1~Lamp4`)에 쓰기 작업 수행
* **서버 데이터 동기화:**
  * PLC에서 읽은 원시 데이터를 물리 공식으로 변환(예: 온/습도 보정, 기압 환산) 후 Flask 웹 서버로 전송 (`/sensor` API)
  * Flask 서버로부터 현재 관리자 모드, 제어 명령, 도어 열림 상태, 정전 및 화재 상태를 주기적으로 가져와 HMI 화면에 반영
* **현장 모니터링 및 시뮬레이션:**
  * Windows Forms UI에 일반, 냉장, 냉동 창고의 실시간 온도를 꺾은선 그래프(Chart)로 렌더링
  * 진동 센서 값 0.5 이상 감지 시 정전 이벤트 자동 트리거
  * 비상 상황(화재 등) 발생 시 창고 온도가 급상승하고 기압이 저하되는 상황을 애니메이션과 물리 공식 램핑(Ramping) 효과로 정밀하게 시뮬레이션

---

## 🚀 시작 가이드 (Quick Start)

### 사전 요구 사항 (Prerequisites)
* **Python 3.8 이상** (웹 서버 실행용)
* **TwinCAT 3 Runtime** (PLC 연동용 - TwinCAT 3 XAE/XAR)
* **Visual Studio 2019 이상** 및 **.NET Framework 4.7.2 이상** (C# HMI 빌드용)

---

### 1. Flask 웹 서버 실행 방법
1. `MAIN_flask1` 디렉토리로 이동합니다.
2. 가상 환경을 생성하고 활성화합니다. (선택 사항)
   ```bash
   python -m venv .venv
   # Windows PowerShell의 경우:
   .venv\Scripts\Activate.ps1
   ```
3. 필요한 패키지를 설치합니다.
   ```bash
   pip install Flask
   ```
4. Flask 애플리케이션을 실행합니다.
   ```bash
   python app.py
   ```
   * 서버는 기본적으로 `http://127.0.0.1:5000`에서 실행됩니다.
   * **초기 로그인 계정 정보:**
     * **관리자 (Admin):** ID: `admin` / PW: `1234`
     * **일반사용자 (User):** ID: `user` / PW: `1111`

---

### 2. C# HMI 프로그램 실행 방법
1. TwinCAT 3 PLC 프로젝트가 활성화되어 있고 런타임이 `Run Mode`인지 확인합니다.
2. `flaskConnect/flaskConnect/flaskConnect.sln` 파일을 Visual Studio로 엽니다.
3. [Form1.cs](file:///c:/Users/sagog/Downloads/폴리텍 프로그래밍_/1학년/과제 자료들/1학년 2학기/IOT 장비제어/IOT_기말/SmartControl/flaskConnect/flaskConnect/Form1.cs#L145)의 TwinCAT ADS AmsNetId 설정을 로컬 PC의 NetID에 맞게 수정합니다:
   ```csharp
   // 기본값은 로컬 런타임(127.0.0.1.1.1) 포트 851입니다.
   client.Connect(new AmsNetId("127.0.0.1.1.1"), 851);
   ```
4. Visual Studio에서 NuGet 패키지(`Newtonsoft.Json`, `Beckhoff.TwinCAT.Ads` 등)가 복원되었는지 확인 후 `F5`를 눌러 프로그램을 시작합니다.
5. C# HMI에서 UI가 정상적으로 출력되고 Flask 서버로 온/습도 데이터가 갱신되는지 확인합니다.

---

## 📡 주요 API 설계 (API Endpoints)

HMI와 웹 서버 간의 통신은 아래 REST API 규격을 따릅니다.

| HTTP 메서드 | 엔드포인트 | 역할 | 데이터 형식 (JSON) |
|---|---|---|---|
| **POST** | `/sensor` | HMI -> Flask로 센서 데이터 전송 | `{"temp": float, "hum": float, "vib": float, "pres": float, "DI0": bool, ...}` |
| **GET** | `/get_control` | HMI -> Flask로 현재 관리자 제어 명령 폴링 | `{"warehouse_power": "on/off", "mode": "normal", "emergency_power": bool, ...}` |
| **GET** | `/api/events/status` | HMI -> Flask로 정전, 화재, 진동, 방화벽 상태 조회 | `{"fire_event": bool, "vib_event": bool, "blackout_event": bool, ...}` |
| **GET** | `/api/normalize/status` | HMI -> Flask로 창고 정상화(이벤트 해제) 요청 여부 확인 | `{"normalize": bool}` |
| **GET** | `/event/get` | HMI -> Flask로 각 창고의 도어 열림 상태 조회 | `{"normal": bool, "cold": bool, "freeze": bool}` |

---

## 📄 라이선스 (License)
본 프로젝트는 학교 교육 및 평가 목적으로 제작되었으므로 상업적 이용 및 재배포 시 주의하시기 바랍니다.

# EYEAR 연결 구조

실제 Node, 월드모델, 중앙 에이전트, 가전 시뮬레이터, 앱이 무엇으로 이어지는지 정리한 문서다 (2026-12-03 최종 시연 기준).
MQTT는 모두 AWS EC2의 Mosquitto 브로커를 거친다. 월드모델에서 중앙으로는 HTTP다. 서버 구성은 [deploy/README.md](../deploy/README.md).

```mermaid
flowchart LR
    N["방1 Node<br/>eyear-node"] <-->|"MQTT ① ③ ④"| B(("MQTT 브로커<br/>AWS EC2"))
    B <-->|"MQTT ① ⑥"| W["월드모델<br/>eyear-worldmodel"]
    B <-->|"MQTT ③ ④ ⑤"| O["중앙 에이전트<br/>eyear-orchestrator"]
    B <-->|"MQTT ⑤ ⑥"| D["가전 시뮬레이터<br/>worldmodel.device_sim"]
    W -->|"HTTP ② ⑦"| O
    A["앱<br/>eyear-app"] -->|"HTTP ⑩ 집 와이파이"| N
    A -. "⑧" .-> W
    A -. "⑨" .-> O
```

실선 = 최종 시연에서 동작, 점선 = 한쪽만 구현. 숫자는 아래 표의 흐름 번호.

## 흐름별 내용과 상태

| # | 무엇을 | 보내는 쪽 → 받는 쪽 | 방식 · 토픽/경로 | 상태 |
|---|---|---|---|---|
| ① | 방 상태 (1초마다 + 바뀔 때), Node 켜짐·꺼짐 | Node → 월드모델 | MQTT `eyear/v0/{room_id}/state`, `eyear/v0/{room_id}/status` | ✅ |
| ② | 집 전체 상태 (WorldSnapshot 2.0) | 월드모델 → 중앙 | HTTP `POST /v2/world/sessions`, `POST /v2/world/snapshots` | ✅ |
| ③ | 말할 문장 ("효창님, 주무실 건가요?") | 중앙 → Node | MQTT `eyear/v0/{room_id}/speak` | ✅ |
| ④ | 질문에 대한 대답, "하이 엘지" 뒤 명령 (텍스트만) | Node → 중앙 | MQTT `eyear/v0/{room_id}/voice/reply`, `eyear/v0/{room_id}/voice/command` | ✅ |
| ⑤ | 가전 명령 | 중앙 → 가전 시뮬레이터 | MQTT `eyear/v0/device/{device_id}/command` (`DEVICE_TRANSPORT=mqtt`) | ✅ |
| ⑥ | 가전 상태·실행 결과 | 가전 시뮬레이터 → 월드모델 | MQTT `eyear/v0/device/{device_id}/state`, `.../result` | ✅ |
| ⑦ | 가전 실행 결과 전달 | 월드모델 → 중앙 | HTTP `POST /v2/world/device-results` | ✅ |
| ⑧ | 사람별 선호 (A 24°C, B 26°C) | 앱 → 월드모델 | 앱 백엔드 `GET /api/world/homes/{id}/app-data` | ⚠️ 앱 쪽만 구현. 시연에서는 월드모델이 `config/app_demo.json`을 읽음 |
| ⑨ | 운영자 제어 (일시정지·재개·초기화) | 앱 → 중앙 | HTTP `POST /v1/control` | ⚠️ 중앙 쪽만 구현 |
| ⑩ | 가족 얼굴·목소리 등록 (특징값만 저장) | 앱 → Node | HTTP `:8770` `/v1/family/...`, 연결 코드 `X-EYEAR-Pairing` | ✅ |

- 원본 영상·음성은 어떤 흐름에도 들어가지 않는다. ④는 인식한 텍스트, ⑩은 Node가 특징값만 남기고 사진·녹음은 버린다.
- 방1만 실물 Node이고, 거실·방2·세탁실은 eyear-node의 가짜 송신기(`publisher.fake_sender --skip room1`)가 같은 형식으로 채운다.
- 형식 문서: Node 메시지 [eyear-node docs/schema_v0.md](https://github.com/HY-LG-EYEAR/eyear-node/blob/main/docs/schema_v0.md),
  WorldSnapshot 2.0 [eyear-worldmodel worldmodel/contract](https://github.com/HY-LG-EYEAR/eyear-worldmodel/tree/main/worldmodel/contract),
  중앙 인터페이스 [eyear-orchestrator README](https://github.com/HY-LG-EYEAR/eyear-orchestrator#interfaces).

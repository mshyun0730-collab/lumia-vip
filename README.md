# lumia-vip

LUMIA COFFEE 모닝 VIP 사전 신청 랜딩페이지 (GitHub Pages: https://mshyun0730-collab.github.io/lumia-vip/)

## 신청 접수 구조 (2026-12-05 연결)

정적 페이지라 서버 없이, 신청 버튼을 누르면 브라우저가 구글 설문지의 `formResponse` 엔드포인트로
값을 바로 POST 합니다(`mode: 'no-cors'`). 응답은 구글 설문지에 저장되고, 설문지에 연결된
구글 시트에 한 줄씩 자동으로 쌓입니다.

| 항목 | 값 |
| --- | --- |
| 설문지(편집) | https://docs.google.com/forms/d/1SX8A42OpBZkxJrbXwpBHCBrjsuv_3uceHJ0xBOTnAoE/edit |
| 응답 시트 | https://docs.google.com/spreadsheets/d/1k7Fsi4HOpqv90dadwZrotQelz2c_3dzBTzp1UEo-IWo/edit |
| formResponse | `https://docs.google.com/forms/d/e/1FAIpQLScSGnire9k2PO1Zb22xOGm5bFJaXrb3UZp1WtkMxdEaoif_RA/formResponse` |

### entry 번호 (index.html 의 `ENTRY`)

| 화면 항목 | entry |
| --- | --- |
| 성함 | entry.693465813 |
| 연락처 | entry.19135655 |
| 희망 회원권 | entry.1587707897 |
| 주로 오실 픽업 시간 | entry.1165531258 |
| 결제 방법 | entry.1664008238 |

설문지의 질문을 **삭제하거나 새로 추가하면 entry 번호가 바뀌므로**, 질문을 고친 뒤에는
설문지 응답 페이지(`/viewform`) 소스의 `FB_PUBLIC_LOAD_DATA_`에서 entry 번호를 다시 확인해
`index.html`의 `ENTRY` 값을 갱신해야 합니다. 선택지 문구(`-o` 옵션)를 바꾼 경우에는
`index.html`의 `<select>` 값도 똑같이 맞춰 주세요. 값이 선택지와 다르면 구글이 응답을 거절합니다.

### 신청이 안 들어올 때 확인 순서

1. 설문지가 `게시됨`·응답 수락 상태인지 (설문지 편집 → 응답 탭)
2. 시트가 설문지에 연결돼 있는지 (응답 탭 → Sheets에서 보기)
3. 위 표의 entry 번호가 현재 설문지와 같은지

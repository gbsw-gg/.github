# gbsw.gg

학교 귀가·귀교 버스 탑승 관리 서비스입니다.

도우미가 종이 명단으로 학생들의 탑승 여부를 확인하던 불편을 줄이기 위해 만들었습니다. 학생은 웹에서 탑승 상태를 입력하고, 도우미와 선생님은 명단과 현황을 확인할 수 있습니다.

## 주요 기능

| 사용자 | 기능 |
|---|---|
| 학생 | 탑승 확인, 사전 미탑승 신청·취소, 호차 변경 신청 |
| 도우미 | 담당 호차 학생 명단과 탑승 현황 확인, 명단 탭에서 5초마다 자동 갱신 |
| 관리자 | 운행 회차 관리, 전체 현황 확인, 도우미 배정, 호차 변경 신청 승인 |

## 팀원

<table>
  <tr>
    <td align="center" width="180">
      <a href="https://github.com/hwnsng">
        <img src="https://github.com/hwnsng.png?size=200" width="100" height="100" alt="김환성 GitHub 프로필" />
        <br />
        <strong>김환성</strong>
      </a>
      <br />
      프론트엔드
    </td>
    <td align="center" width="180">
      <a href="https://github.com/yihyle">
        <img src="https://github.com/yihyle.png?size=200" width="100" height="100" alt="HyeonSeok Lee GitHub 프로필" />
        <br />
        <strong>HyeonSeok Lee</strong>
      </a>
      <br />
      프론트엔드
    </td>
    <td align="center" width="180">
      <a href="https://github.com/KwonJH614">
        <img src="https://github.com/KwonJH614.png?size=200" width="100" height="100" alt="권재현 GitHub 프로필" />
        <br />
        <strong>권재현</strong>
      </a>
      <br />
      백엔드
    </td>
  </tr>
</table>

## 저장소

| 저장소 | 설명 |
|---|---|
| [gbsw.gg-Client](https://github.com/gbsw-gg/gbsw.gg-Client) | Next.js, React, TypeScript로 구현한 학생·도우미·관리자 화면 |
| [gbsw.gg-server](https://github.com/gbsw-gg/gbsw.gg-server) | 서비스 백엔드 API |

프론트엔드 실행 방법과 화면 예시는 클라이언트 저장소의 README에서 확인할 수 있습니다.

## 개발과 운영

학교 버스 운행에 도입한 뒤 직접 사용하고, 도우미와 담당 선생님의 의견을 받아 개선해 왔습니다. 명단을 확인할 때마다 새로고침해야 했던 불편을 줄이기 위해 자동 갱신을 추가했습니다.

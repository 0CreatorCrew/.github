# 🏆 SKALA 4기 판교캠퍼스 대상 수상작

<img align="right" width="252" height="142" alt="image" src="https://github.com/user-attachments/assets/45cd593b-0ff8-4d9c-bb99-bdb177b4dd17" />

> **소속** : SKALA 4기 파이널 프로젝트 / 판교 8반 3팀 영크크(YoungCreatorCrew)
>
> **기간** : 2026.11.02 ~ 2026.12.11
>
> **팀 구성** : 4명
>
> **수상** : 대상 (공동 1위)

<br clear="right"/>

## 💊 일탈딱깔센 AI Agent 서비스

> PPT URL : [🔗](https://github.com/0CreatorCrew/Docs/blob/main/[P8-3]%20%EC%9D%BC%ED%83%88%EB%94%B1%EA%B9%94%EC%84%BC%20AI%20Agent_%EC%B5%9C%EC%A2%85%EB%B0%9C%ED%91%9C_PPT.pdf)

### 서비스 정의
> RCA Agent와 CAPA Agent로 고형제 수율 일탈을 분석하고 관리하는 AI 서비스로 공정 엔지니어와 품질 담당자(QA)의 일탈 업무 생산성 향상을 기대합니다.
> 
> 구체적으로는 배치별 수율을 모니터링하고 일탈 발생 시 담당자에게 실시간으로 알립니다. 또한 RCA(근본원인분석) Agent는 공정 데이터와 통계 분석을 바탕으로 근본 원인 후보와 판단 근거를 제시합니다. 더 나아가 CAPA(시정 및 예방 조치) Agent는 분석 결과를 바탕으로 원인별 시정·예방조치를 제안합니다. 최종적으로 보고서 초안 작성부터 담당자 검토·승인, 유효성 평가 및 사건 종결까지 일탈 처리 전 과정을 지원합니다.

### Backgrounds

> 제약 제조 현장에서는 수율 일탈이 발생하면 원인을 규명하고 재발 방지 조치까지 기록해야 합니다.<br>
> 경미한 일탈 한 건을 조사하는 데 생산 운영 담당자는 **약 5.3시간**을 소요합니다.<sup>[1](#ref-1)</sup><br>
> 전자배치기록(EBR)을 도입한 사례에서도 품질 담당자의 기록 검토에 **배치당 5~7시간**이 소요됩니다.<sup>[2](#ref-2)</sup>

### Pain Point & Solution

| 담당자 | 업무상 어려움 | 해결 방법 |
| --- | --- | --- |
| 공정 엔지니어 | 여러 배치의 수율과 과거 유사 사례를 일일이 찾아 비교해야 합니다. | **대시보드**에서 배치별 수율을 비교하고 **챗봇**으로 유사 사례를 검색합니다. |
| 공정 엔지니어 | 여러 공정 변수 중 무엇부터 조사할지 판단하기 어렵습니다. | **RCA Agent**가 공정 기록을 통계적으로 분석해 근본 원인 후보를 근거와 함께 우선순위별로 제시합니다. |
| 품질 담당자(QA) | 원인별로 문제를 바로잡고 재발을 막을 조치를 마련해야 합니다. | **CAPA Agent**가 원인별로 시정조치와 예방조치를 구분해 제안합니다. |
| 품질 담당자(QA) | 보고서마다 검토 이력과 승인 요청을 수시로 확인해야 합니다. | **실시간 알림**으로 검토·승인 요청을 받고, 사건별로 보고서 진행 상태와 이력을 확인합니다. |


### 시연 영상
> Full 영상 URL : [🔗](https://drive.google.com/file/d/1ujBklZT3vpyhXjzavk7t8rQ2YvWtXVw8/view?usp=sharing)


#### (1) 공정 엔지니어의 `수율 일탈 발생 ~ RCA 분석 완료`까지의 플로우

https://github.com/user-attachments/assets/00f2bbba-602a-45a1-8b49-fe073b3a02f5

#### (2) 품질 담당자의 `RCA 승인 ~ CAPA 계획 후 유효성 평가`까지의 플로우

https://github.com/user-attachments/assets/49ebc662-085a-4260-9720-1857d3b00a32


### 역할

<table width="100%">
  <tr>
    <td align="center" valign="top" width="240">
      <a href="https://github.com/thisischeese">
        <img src="https://github.com/thisischeese.png?size=120" width="100" height="100" alt="최다은"/>
      </a>
      <br><b>최다은</b>
      <br><sub>PM · Backend · AI</sub>
    </td>
    <td align="center" valign="top" width="240">
      <a href="https://github.com/Yelli915">
        <img src="https://github.com/Yelli915.png?size=120" width="100" height="100" alt="권예리"/>
      </a>
      <br><b>권예리</b>
      <br><sub>AI · Data</sub>
    </td>
    <td align="center" valign="top" width="240">
      <a href="https://github.com/YooGyeongMo">
        <img src="https://github.com/YooGyeongMo.png?size=120" width="100" height="100" alt="유경모"/>
      </a>
      <br><b>유경모</b>
      <br><sub>Infra · Frontend</sub>
    </td>
    <td align="center" valign="top" width="240">
      <a href="https://github.com/yyjkimm0">
        <img src="https://github.com/yyjkimm0.png?size=120" width="100" height="100" alt="김연주"/>
      </a>
      <br><b>김연주</b>
      <br><sub>Frontend</sub>
    </td>
  </tr>
  <tr>
    <td align="center" valign="top">
      서비스 기획 및 설계<br>
      Backend API 개발<br>
      RCA Agent 개발<br>
      Chat Agent 개발
    </td>
    <td align="center" valign="top">
      서비스 기획 및 설계<br>
      합성 데이터셋 구축<br>
      Vector DB 구축<br>
      CAPA Agent 개발
    </td>
    <td align="center" valign="top">
      서비스 기획 및 설계<br>
      UI/UX 설계 및 아키텍처 설계<br>
      프론트엔드 개발 전반 및 성능 최적화<br>
      쿠버네티스(EKS) 인프라 및 CI/CD 무중단 배포
    </td>
    <td align="center" valign="top">
      담당자별 화면<br>
      보고서·승인 연동<br>
      CAPA 플로우 구현<br>
      SSE 알림 연동
    </td>
  </tr>
  <tr>
    <td align="center">
      <a href="https://github.com/thisischeese">
        <code>@thisischeese</code>
      </a>
    </td>
    <td align="center">
      <a href="https://github.com/Yelli915">
        <code>@Yelli915</code>
      </a>
    </td>
    <td align="center">
      <a href="https://github.com/YooGyeongMo">
        <code>@YooGyeongMo</code>
      </a>
    </td>
    <td align="center">
      <a href="https://github.com/yyjkimm0">
        <code>@yyjkimm0</code>
      </a>
    </td>
  </tr>
</table>

<br>


### References

1. <a id="ref-1"></a>Chviruk, B., et al. (2017).
   [Transforming Deviation Management](https://www.bioprocessintl.com/risk-management/transforming-deviation-management).
   *BioProcess International*, 15(8), 12–17.

2. <a id="ref-2"></a>Mohanvel, S. S. (2026).
   [From paper to platform: Electronic batch record engineering for pharmaceutical manufacturing](https://www.iise.org/iemagazine/2026-07/html/subash/subash.html).
   *ISE Magazine*, 58(7), p. 30, Table 2.

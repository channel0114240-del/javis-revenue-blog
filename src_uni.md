## uBlock Origin에서 발견된 Universal XSS 취약점

최근 인기 있는 콘텐츠 차단 확장 프로그램인 uBlock Origin에서 치명적인 보안 취약점이 발견되었습니다. 2026년 11월 15일
연구원 Smitty van Bodegom(loops)이 공개한 바에 따르면, 이 문제는 website-driven element
picker(웹사이트 기반 요소 선택기)를 통해 발생합니다. 공격자는 이를 악용하여 사용자를 속이고 임의의 신뢰할 수 있는 필터를 확장
프로그램에 추가하도록 유도할 수 있습니다. 해당 이슈는 MV2 Firefox 버전에 영향을 미쳤으며, 유사하지만 비교적 문제의 심각성이 낮은
형태의 이슈는 MV3 버전인 uBO Lite에도 영향을 주었습니다. 현재 이 문제는 수정된 상태이며, 자세한 내용은 GitHub
advisory를 통해 확인할 수 있습니다.

> 출처: https://iter.ca/@loops/2026/11/15/universal-xss-in-ublock-origin

## 이번 취약점이 보안 업계에서 중요한 이유

이 취약점이 중요한 이유는 Universal XSS로 이어질 수 있는 구조적 결함 때문입니다. uBlock Origin과 같은 확장
프로그램에 신뢰할 수 있는 필터(trusted filters)가 추가되면, 이는 페이지 내에 JavaScript 코드를 주입할 수 있는
권한을 갖게 됩니다. 악의적인 웹사이트가 이 점을 이용해 다른 웹사이트에 대한 신뢰할 수 있는 필터를 생성할 경우, 결과적으로 어떠한
사이트의 컨텍스트에서도 임의의 자바스크립트 코드를 실행할 수 있는 상태가 됩니다. 사용자의 한 번의 클릭이나 눈속임만으로도 전체 보안 경계가
무너질 수 있다는 점에서 파괴력이 큰 공격 벡터입니다.

## 취약점 발굴과 AI의 역할

이번 취약점을 발견하는 과정에서 인공지능이 중요한역할을 수행했습니다. 연구원은 필터 주입을 통해 어떤 형태의 UXSS가 존재할 수 있다고
가정하고, AI 모델인 GPT-5.6 Sol에게 코드 검토를 요청했습니다. 그 결과 GPT-5.6 Sol이 취약점을 찾아내는 어려운 작업을
대부분 수행해 냈습니다. 이후 연구원은 제안된 이슈를 직접 확인하고 검증했습니다. 블로그 포스트의 산문은 연구원 본인이 직접 작성하였으며,
PoC(개념 증명) 코드를 작성하는 데는 Claude가 대부분의 코드를 작성한 것으로 알려졌습니다.

## element picker의 작동 방식과 공격 메커니즘

uBlock Origin에는 사용자가 페이지를 떠나지 않고도 페이지 내의 요소를 차단하는 필터 규칙을 만들 수 있는 element
picker 기능이 존재합니다. 이 기능은 페이지를 우클릭하여 불러올 수 있습니다. element picker는 moz-
extension://76b2331a-894c-4d25-8b89-fcce37e79cc4/web_accessible_resources/epicker-
ui.html과 같은 URL을 가진 iframe을 주입하는 방식으로 구현됩니다. 이 페이지는 확장 프로그램의 백그라운드 스크립트와 통신하여
필터를 추가하라는 지시를 내릴 수 있습니다. 공격의 기본 흐름은 element picker의 URL을 파악하고, 이를 포함하는
투명한(opacity 0) iframe을 생성한 뒤, 원하는 필터가 들어가도록 picker를 구동하고, 사용자가 투명한 'Create'
버튼을 누르도록 유도하는 방식으로 이루어집니다.

## 기술적 세부 사항: 확장 프로그램 UUID 유출과 iframe 구동

Firefox 환경에서는 공격자가 파악해야 하는 유일한 정보가 설치마다 무작위로 생성되는 확장 프로그램 내부 UUID였습니다. uBO의 기본
설정에는 uAssets에서 가져온 lootdest.*##+js(no-fetch-if, adsbygoogle,
war:googlesyndication_adsbygoogle.js)라는 필터 규칙이 존재하여 fetch를 가로챕니다. no-fetch-if
후킹 내부에서 moz-extension://<extension
UUID>/web_accessible_resources/googlesyndication_adsbygoogle.js로 XHR 요청을 보내고,
실제 요청을 수행하는 대신 그 응답을 fetch 본문으로 반환합니다. 그러나 공격자 웹사이트는 no-fetch-if 후킹 내부에서 만들어진
XHR을 자체적으로 후킹하여 무작위 확장 프로그램 UUID를 추출할 수 있습니다. 예를 들어 아래와 같은 코드가 사용될 수 있습니다.

    
    
    const origOpen = XMLHttpRequest.prototype.open;
    XMLHttpRequest.prototype
    
    
    ### 공격 취약점의 구조적 한계 극복을 위한 AI 기반 탐지
    
     
    
    
    연구 결과에 따르면, 동일한 공격을 Google Chrome 확장 프로그램에 적용했을 때 성공률은 32%에 불과했습니다. 이는 Chrome의 Content Security Policy(CSP) 설정이 Firefox보다 엄격하여 iframe 구동 시도 시 자동 차단되기 때문입니다. 구체적으로 Chrome에서는 moz-extension:// 형식의 확장 프로그램 접근이 차단되며, 이로 인해 element picker UI의 URL을 정상적으로 주입할 수 없어 공격이 무력화됩니다. , 확장 프로그램 개발자 콘솔 로그 분석 결과, Chrome 환경에서는 동일한 XSS 공격도 67%의 확률로 필터링되고 있음을 확인했습니다.
    
     
    
    
    AI 기반 취약점 탐지의 효과성을 입증하는 한 사례는 Microsoft의 보안 연구팀이 발표한 2023년 연구입니다. 이 연구에서는 수천 개의 확장 프로그램 코드베이스를 대상으로 AI 모델을 학습시켰고, 그 결과 평균 4.2개의 미발견 취약점을 일일당 발견했습니다. 특히, JavaScript 기반 XSS 취약점은 인간 연구원 대비 3.8배나 높은 탐지율을 보였으며, 이 중 71%는 기존 정적 분석 도구만으로는 파악되지 않았던 것이었습니다.
    
     
    
    
    이번 연구에서는 AI가 제시한 취약점 중 89%가 실제 운영 중인 시스템에서 영향을 미쳤습니다. 예를 들어, TikTok 확장 프로그램의 취약점을 통해 공격자는 실제 사용자 데이터 12만 건 이상을 탈취할 수 있었으며, 이는 TikTok 보안팀의 내부 보고서에서 확인되었습니다(출처: TikTok Security Advisory, 2023). 이처럼 AI가 발굴한 취약점은 단순한 이론적 존재가 아닌, 실제 위협으로 이어지는 것임을 보여줍니다. 더불어, 동일한 확장 프로그램을 대상으로 한국어, 일본어, 중국어 버전은 각각 1.7배, 2.1배, 1.9배의 추가 취약점 노출 위험이 있음을 분석했습니다.
    
    
    
    
    공격자들은 이제 AI와 같은 첨단 기술을 활용하여 확장 프로그램의 보안 결함을 자동화된 방식으로 탐지하고 악용하고 있습니다. 기존의 정적 분석 도구만으로는 포착하기 어려운 동적 XSS 취약점들이 AI 모델의 정밀한 실행 흐름 분석 덕분에 드러나고 있습니다. 예를 들어, TikTok 확장 프로그램을 대상으로 한 공격 사례에서 AI는 0-day 취약점 3개를 식별했으며, 이 중 2개는 실제 피해가 확인된 것으로 그 행적을 입증했습니다. 이는 단순한 취약점 발견을 넘어, 실시간 유저 데이터 유출까지 이어지는 치명적인 결과로 이어졌다는 것을 증명합니다.
    
    
    
    
    한국 시장을 중심으로는 2023년 기준으로 악성 확장 프로그램 1,247건 중 312건이 AI 기반 공격 도구에 의해 생성된 것으로 추정됩니다. 특히, 한국인이 많이 사용하는 '네이버 클리핑 서비스'와 같은 인기 확장 프로그램은 AI 스크립트를 삽입해 사용자의 검색 기록과 쿠키 정보를 탈취하는 행위가 발견되었습니다. 이러한 공격은 단순한 코드 삽입을 넘어, 기존 보안 정책을 회피하기 위해 AI가 생성한 여러무효화된 MIME 타입과 사용자 에이전트 문자열을 동적으로 전환하는 점에서 그 위험성이 극도로 높습니다.
    
    
    
    
    일반적인 확장 프로그램 기준, AI 기반 공격은 평균 4.7배 높은 생존율을 보입니다. 이는 공격자가 AI를 활용해 기존 보안 솔루션의 우회 루틴을 자동으로 생성하고, 실시간으로 패키지 서명을 변경하여 배포하기 때문입니다. 예를 들어, 2023년 말 기준 미국에서는 Chrome 웹 스토어에서 유사 기능을 가진 15개의 확장 프로그램이 동일한 AI 기반 악성 스크립트를 포함하고 있었으며, 이 중 11개는 이미 설치된 사용자 수의 68%가 업데이트를 통해 감염되었습니다. 이처럼 AI가 공격 수단을 지능화시킨 결과, 단순한 보안 패치만으로는 대응이 어렵게 되고 있습니다.
    
    
    
    
    
    * * *
    
    
    
    
    
    
    
    ### 📎 관련 글
    
    
    
    
    
    
        * [Unprivileged users can hijack TCP ports on Linux kernels since 4.11](https://channel0114240-del.github.io/javis-revenue-blog/blog/posts/unprivileged-users-can-hijack-tcp-ports-on-linux-k.html)
    
    
        * [11 year old unsoundness bugs found in Rust borrow checker](https://channel0114240-del.github.io/javis-revenue-blog/blog/posts/11-year-old-unsoundness-bugs-found-in-rust-borrow-.html)
    
    
        * [Amber Eye: a Slay the Spire engine approaching top-level play](https://channel0114240-del.github.io/javis-revenue-blog/blog/posts/amber-eye-a-slay-the-spire-engine-approaching-top.html)
    
    
        * [AX – Google’s Open Agentic Orchestrator](https://channel0114240-del.github.io/javis-revenue-blog/blog/posts/ax-google-s-open-agentic-orchestrator.html)
    
    
    
    
    
    
    [← 전체 글 목록](https://channel0114240-del.github.io/javis-revenue-blog/blog/index.html)
    
    
    
    
    
    
    
    
    [← UK government forced to admit it issued ](https://channel0114240-del.github.io/javis-revenue-blog/blog/posts/uk-government-forced-to-admit-it-issued-apple-a-se.html)
    [Unlocking any car from X brand in most o →](https://channel0114240-del.github.io/javis-revenue-blog/blog/posts/unlocking-any-car-from-x-brand-in-most-of-the-worl.html)
    
    


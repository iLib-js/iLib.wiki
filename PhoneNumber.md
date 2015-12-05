## How to Implementation
 1. 전화번호 포맷팅은 General 한 Standard Rule 이 존재 하지 않는다.
 2. Wiki, [E.164](https://en.wikipedia.org/wiki/E.164), [Numbering Plan](https://www.numberingplans.com/)
 3. 위의 싸이트들을 참고하여 각국의 Numbering Plan 을 확인하고, 해당 나라의 WebSite등도 참고하여 자료를 수집한다. 
 4. PhoneNumber Formatting은 Local Call, International Call, Emergency, Mobile, International Mobile, Service Number 등에 따라 포맷팅 형식이 달라지고, 사용자가 번호가 입력중일 경우, 완료 되었을 경우에 따라서도 포맷팅이 달라질 수 있다.
 5. 각 나라에 따라 포맷팅은 자릿수, 사용기호가 다르기 때문에 충분한 조사를 통하여, General 한 케이스를 뽑아내어 포맷팅을 지원해야 한다. 
### BERT 개론
* 카카오 정리 글
  * https://docs.likejazz.com/bert/
* 솔트룩스 김성현님 강의
* 1강: https://www.youtube.com/watch?v=qlxrXX5uBoU&t=6s
  * 워드임베딩
* 2강: https://www.youtube.com/watch?v=zia49ZyKiX0
  * 언어모델
  * RNN --> attention 모델 --> self-attention 모델 --> multi-head self-attention 모델 --> transformer 모델
    * multi-head attention으로 이루어진 encoder를 여러 층 쌓아서 encoding 수행
* 3강: https://www.youtube.com/watch?v=riGc8z3YIgQ
  * BERT: bi-directional transformer로 이루어진 언어모델
  * 잘 만들어진 BERT pre-trained 언어모델 위에 1개의 classification layer만 부착해서 다양한 NLP task 수행
  * pre-train: masked language model과 next sentence prediction 수행

* BERT 소개 및 챗봇 실습 세미나를 정리
  * https://ai3040.tistory.com/2
![bert](https://t1.daumcdn.net/cfile/tistory/9999DB3A5C1B46191A)

* BERT 분해하기 (한글블로그)
  * https://m.blog.naver.com/antler07/222067358162
  * https://m.blog.naver.com/antler07/222075635953
  * https://m.blog.naver.com/antler07/222082909969

## BERT fine-tuning
* https://m.blog.naver.com/PostView.naver?blogId=antler07&logNo=222066071573

### BERT 적용 실험 - QnA 문장 유사도 (이진분류기반)
* https://github.com/hanxiao/bert-as-service
* 중고차 대출시 필요서류 알고 싶습니다. (768차원 임베딩) --> 중고차 대출을 받을려고요. 필요한 서류가 뭔가요? (58점)
* sent2vec 10개의 문장 후보 추출 (top10 내에 98% 존재)
 * sent2vec + bert이진분류 (90점)으로 상승

### BERT 구현하기
* pytorch로 구현
  * https://inhyeokyoo.github.io/project/nlp/bert-issue/

### BERT와 GPT 비교
* https://inhyeokyoo.github.io/project/nlp/bert-review/#a4--comparison-of-bert-elmo-and-openai-gpt
![구조비교](https://user-images.githubusercontent.com/47516855/103156160-49709880-47e9-11eb-89e6-886dda9f86ff.png)
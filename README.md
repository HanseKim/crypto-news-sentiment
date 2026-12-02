# 암호화폐 뉴스의 강세·약세 분류 데이터

영어 암호화폐 뉴스 제목과 요약을 읽고 CryptoPanic 이용자들의 시장 전망을 분류하는 수업 프로젝트용 데이터입니다.

- `text`는 원본 뉴스 제목과 요약을 합친 텍스트입니다.
- `market_direction`은 이용자 투표를 바탕으로 만든 라벨입니다. 강세(`bullish`) 7,605건과 약세(`bearish`) 5,982건을 포함합니다.

원본 23,301건에서 중립을 제외하고 두 열을 UTF-8 CSV로 저장했습니다. 제작자는 Walter Hernandez Cruz, Peter Devine, Nikhil Vadgama, Paolo Tasca, Jiahua Xu입니다. [DLT-Sentiment-News 원본](https://huggingface.co/datasets/ExponentialScience/DLT-Sentiment-News)

데이터에는 [Creative Commons Attribution–NonCommercial 4.0 International](https://creativecommons.org/licenses/by-nc/4.0/)이 적용됩니다.

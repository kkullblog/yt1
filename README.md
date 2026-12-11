<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>관악구 신주소 → 구주소 변환기</title>
<style>
  body {
    font-family: 'Malgun Gothic', sans-serif;
    background-color: #f4f6f9;
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
    margin: 0;
  }
  .container {
    background: #ffffff;
    padding: 30px;
    border-radius: 12px;
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
    width: 100%;
    max-width: 480px;
  }
  h2 {
    margin-top: 0;
    color: #222;
    font-size: 20px;
    text-align: center;
  }
  .search-btn {
    width: 100%;
    padding: 14px;
    background-color: #2563eb;
    color: white;
    border: none;
    border-radius: 8px;
    font-size: 16px;
    font-weight: bold;
    cursor: pointer;
    margin-bottom: 20px;
  }
  .search-btn:hover {
    background-color: #1d4ed8;
  }
  .result-box {
    background-color: #f8fafc;
    border: 1px solid #e2e8f0;
    border-radius: 8px;
    padding: 16px;
    display: none;
  }
  .result-item {
    margin-bottom: 12px;
  }
  .result-item:last-child {
    margin-bottom: 0;
  }
  .label {
    font-size: 12px;
    color: #64748b;
    font-weight: bold;
    display: block;
    margin-bottom: 4px;
  }
  .value {
    font-size: 15px;
    color: #0f172a;
    font-weight: 600;
    word-break: keep-all;
  }
  .highlight {
    color: #2563eb;
  }
</style>
</head>
<body>

<div class="container">
  <h2>신주소 → 구주소(법정동·행정동) 검색</h2>
  <button class="search-btn" onclick="execDaumPostcode()">신주소(도로명주소) 검색하기</button>

  <div class="result-box" id="resultBox">
    <div class="result-item">
      <span class="label">입력한 신주소 (도로명주소)</span>
      <div class="value" id="roadAddr">-</div>
    </div>
    <div class="result-item">
      <span class="label">구주소 (법정동 지번주소)</span>
      <div class="value highlight" id="jibunAddr">-</div>
    </div>
    <div class="result-item">
      <span class="label">관할 행정동 (청룡동, 조원동 등)</span>
      <div class="value highlight" id="hname">-</div>
    </div>
  </div>
</div>

<!-- 카카오 우편번호 서비스 스크립트 -->
<script src="https://daumcdn.net"></script>
<script>
  function execDaumPostcode() {
    new daum.Postcode({
      oncomplete: function(data) {
        // 1. 도로명 주소
        var roadAddr = data.roadAddress;
        
        // 2. 지번 주소 (법정동 기준 구주소)
        // 사용자가 도로명 주소를 선택했을 때 지번 주소가 autoJibunAddress에 담기는 경우 처리
        var jibunAddr = data.jibunAddress ? data.jibunAddress : data.autoJibunAddress;
        
        // 3. 행정동 이름 (예: 청룡동, 조원동, 미성동 등)
        var hname = data.hname ? data.hname : '정보 없음 (법정동과 동일하거나 미제공)';

        // 화면에 출력
        document.getElementById('roadAddr').innerText = roadAddr;
        document.getElementById('jibunAddr').innerText = jibunAddr;
        document.getElementById('hname').innerText = data.sigungu + ' ' + hname;
        document.getElementById('resultBox').style.display = 'block';
      }
    }).open();
  }
</script>

</body>
</html>

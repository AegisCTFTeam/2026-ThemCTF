- solved by @YeonHo0718

PNG 파일 안에 IDAT 청크 값 1080px 폭의 추가 541px가 더 들어있습니다.

IHDR 높이가 1080으로 되어 있어서 하단 숨겨진 영역이 보이지 않습니다.

따라서 높이 값을 수정하고 CRC를 재계산하여 수정해두면 플래그를 획득할 수 있습니다.

![images](../../images/kanye.jpg)

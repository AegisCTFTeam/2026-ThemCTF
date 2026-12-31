- solved by @YeonHo0718

텍스트파일 속의 중국어 문자의 hex값의 최솟값과 최댓값의 차이가 정확히 94였습니다.
보통 printable ascii 가 94~96개 정도라고 하는데 해당 범위와 개수가 일치합니다.

```
chr(ord(c) - 0x7c2a + 33)
```
위 수식을 적용하고 나서, 하단과 같은 외계어가 나왔습니다.

`('&%$#8\~}|{81Uwvut1*Nponl$Hjihfedz!?a<<t:x876WV!20iQm-,w*K... `

`Malbolge` 라는 언어로 난독화 되어있던 것을 확인했습니다.

그래서 위 값을 복호화해서 나온 raw byte값은 하단과 같습니다.

`5448454d3f214354467bc2b3c3bac2ba64c2bb3563c2ab66c2b1242dc2a7c2b955c3b5277d` 였고 이 값을 utf8로 바꿔 Flag를 획득할 수 있습니다.

![images](../../images/Gibberish.jpg)

- Flag: `THEM?!CTF{³úºd»5c«f±$-§¹Uõ'}` or `THEM?!CTF{Â³ÃºÂºdÂ»5cÂ«fÂ±$-Â§Â¹UÃµ'`

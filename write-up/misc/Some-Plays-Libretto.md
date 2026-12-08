- solved by @YeonHo0718

rot6 로 풀면 Shakespeare Programming Language 형태로 보이는 문장이 출력된다.
Shakespeare Programming Language 에 대해 찾아보면 
```
Romeo:
Open your mind!

Juliet:
Am I as good as thee?
```

이게 
```
Romeo=input()
if Juliet==Romeo:
```

이런 방식의 프로그래밍 문법을 사용하는 것을 확인할 수 있다. 

모든 `Am I as good as thee?` 를 `Am I as good as I?` 로 바꿔서 실행했더니 `bro might actually be shakespeare`가 나왔고

이걸 문제 요구대로 `leetspeak`로 제출하면 솔브할 수 있다.

- Flag: THEM?!CTF{br0_m16h7_4c7u4lly_b3_5h4k35p34r3}

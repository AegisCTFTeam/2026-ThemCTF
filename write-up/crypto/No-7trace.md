- solved by @YeonHo0718

하단 solve.py로 플래그를 획득했습니다. 
```
suffix_str = '03081127692533913997381228658418928780421416188103339458770036280397929450297959557812089439331054492922876854076547798835969658432397983993314299716042752'
length_suffix = len(suffix_str) # 155

target = int(suffix_str)
mod_5 = 5 ** length_suffix

# 법 5^155에 대한 2^77777의 모듈러 역수 구하기
inv_2_pow = pow(2, -77777, mod_5)

# a 값 복원
a = (target * inv_2_pow) % mod_5

# 정수를 바이트 문자열로 변환하여 플래그 확인
flag = a.to_bytes((a.bit_length() + 7) // 8, byteorder='big')
print(flag.decode(errors='ignore'))
```

- Flag: THEM?!CTF{NUMB3R_TH30R3M_1S_FUN}

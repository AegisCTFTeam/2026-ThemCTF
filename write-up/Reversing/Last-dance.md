- solved by @YeonHo0718

lua 파일을 luac 파일로 저장하게한 다음, `unluac.jar` 라는 툴로 디컴파일하였고, 복호화 과정에서 codex를 활용했습니다.

디컴파일한 루아 파일의 마지막줄 `return vvgvyardzn(...)` 를 하단과 같이 변환합니다.

```
local function modinv(a)
  a = a % 257
  for i = 1, 256 do
    if a * i % 257 == 1 then
      return i
    end
  end
  error("no inverse for " .. tostring(a))
end

local function solve_flag()
  local width = 37
  local aug = {}
  for row = 0, width - 1 do
    aug[row + 1] = {}
    local base = row * width
    for col = 1, width do
      aug[row + 1][col] = vofzpyxeejm(vliwbofxr[base + col], col - 1)
    end
    aug[row + 1][width + 1] = vvxotttkhsrif(vhpkgzjjryvst[row + 1], row)
  end

  for col = 1, width do
    local pivot = col
    while pivot <= width and aug[pivot][col] % 257 == 0 do
      pivot = pivot + 1
    end
    if pivot > width then
      error("singular matrix at column " .. tostring(col))
    end
    aug[col], aug[pivot] = aug[pivot], aug[col]

    local inv_pivot = modinv(aug[col][col])
    for j = col, width + 1 do
      aug[col][j] = aug[col][j] * inv_pivot % 257
    end

    for row = 1, width do
      if row ~= col then
        local factor = aug[row][col] % 257
        if factor ~= 0 then
          for j = col, width + 1 do
            aug[row][j] = (aug[row][j] - factor * aug[col][j]) % 257
          end
        end
      end
    end
  end

  local chars = {}
  for i = 1, width do
    chars[i] = string.char(aug[i][width + 1])
  end
  return "THEM?!CTF{" .. table.concat(chars) .. "}"
end

local flag = solve_flag()
print(flag)
print("vm accepts:", vvgvyardzn(flag))
```

- Flag: THEM?CTF{m37474bl35_4r3_cur53d_ok_ok;;!!_ok;:!}

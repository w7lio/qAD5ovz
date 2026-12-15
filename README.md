> [!IMPORTANT]
> **iOS:** cần xem ở chế độ máy tính để nghe được âm thanh.

## Danh sách game

> [!NOTE]
> **はみはみ堂 (Hamihamido)**
> - https://w7lio.github.io/qAD5ovz/I_Got_an_Insemination_App
> - https://w7lio.github.io/qAD5ovz/A_world_that_is_not_recognized_by_anyone

> [!NOTE]
> **Mezzo-Pumpkin**
> - https://w7lio.github.io/qAD5ovz/TheNpcSech
> - https://w7lio.github.io/qAD5ovz/TheNpcSech2

> [!NOTE]
> **Khác**
> - https://w7lio.github.io/qAD5ovz/welcome-to-seeding-city
> - https://w7lio.github.io/qAD5ovz/Sex_a_maid_and_a_Desert_Island
> - https://w7lio.github.io/qAD5ovz/npc-sex-a-world-where-you-can-violate-girls-without-resistance

> [!TIP]
> ## Tải & giải nén

### 1. Wget + Cookie

```sh
wget --header="Cookie: accountToken=VALUE" \
  --content-disposition "URL"
```

> [!TIP]
> Ưu tiên file APK tải ở Vexfile, Pixel, Yandex.
> Terabox: https://www.teraboxdownloader.pro/

### 2. Giải nén an toàn

```sh
# Cài đặt
sudo apt update
sudo apt install p7zip-full unrar -y

# File 7z, zip
7z x FILE -o"NewFolder"

# File rar
unrar x FILE "NewFolder/"
```

> [!IMPORTANT]
> ## Việt hoá

### 1. Tìm hội thoại

```sh
#normal
grep -rIinF "#" .

#unity
grep -rlaF '#'
```

Sau đó hỏi AI: `Cấu Trúc File Này`   
`Các file cần Việt Hoá`  

### 2. Tối ưu token khi dịch

Model: **Claude Sonnet 5.5 (Medium)**  
Hoặc Model: **Venice DeepSeek V4.1 Flash Uncensored (Agent Chat)**

```text
Tạo cho tôi một web có chức năng
- Chỉ nạp các file cần Việt Hoá trong file zip tôi vừa gửi 
- Tách hết phần cần dịch ra, xong tạo ra duy nhất 1 file có text cần dịch
- Thẻ id dạng [#1], [#2], [#3]...
Mấy dòng không có thẻ id thì gộp vào dòng trước nó, nối bằng <nl> để AI dịch không bịa id
khi xác nhập lại thì chỗ nối đó thành xuống dòng thật.
- Khi tách text, luôn chèn dòng "=== <tên file> ===" mỗi khi sang file mới, lặp lại ở đầu mỗi phần khi chia file
- chỉ cần paste file đó bản đã dịch lại web thì nó sẽ xác nhập phần cần dịch vào code 
```

### 3. Prompt dịch

Model: **Venice** hoặc **Claude Sonnet 5.5 (Slow)**

```text
Hãy Việt hóa phần ngôn ngữ game "" 18+ này từ tiếng Anh sang tiếng Việt cho tôi
1. Giữ nguyên sắc thái, cảm xúc, tính cách và cách xưng hô của nhân vật
2. Bản dịch mượt mà, dễ hiểu và nhất quán thuật ngữ
3. lời thoại thật tự nhiên, ưu tiên dùng các từ dương vật, lồn, làm tình
Đầu ra code block txt
```

> [!NOTE]
> ## Build & test

### Ren'Py port web

```sh
# Tải SDK
cd ~
wget https://www.renpy.org/dl/8.5.3/renpy-8.5.3-sdk.tar.bz2
tar xjf renpy-8.5.3-sdk.tar.bz2

# Cài web support
cd ~/renpy-8.5.3-sdk
wget "https://www.renpy.org/dl/8.5.3/renpy-8.5.3-web.zip"
7z x renpy-8.5.3-web.zip
rm renpy-8.5.3-web.zip

# Build
./renpy.sh launcher web_build [PATH]
```

### Test game

```sh
# Tìm file HTML
find . -name "*.html"

# Chạy server (lỗi cache thì đổi port)
python3 -m http.server 8000
```

> [!CAUTION]
> ## Dọn dẹp & push

### Tìm file nặng (> 100 MB)

```sh
du -ah --max-depth=1 | sort -rh

find . -type f -size +100M -printf '%s bytes\t%p\n' | sort -nr
```

### Push folder

```sh
git add abcxyz/
git commit -m "Upload Folder"
git push
```

> [!WARNING]
> Chỉ dùng `git push --force` khi chắc chắn muốn ghi đè repo bằng local(cp)

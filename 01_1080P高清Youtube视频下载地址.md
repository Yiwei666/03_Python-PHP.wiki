2023年1月2日更新。

原理是利用在线视频转换网站来解析YouTube视频地址，从而实现下载YouTube视频的目的。

翻墙打开视频转换网站：

网站1：https://youtube4kdownloader.com/

网站2：https://tools.liu.app/youtube

网站3：https://v.hi.sy/

网站4：https://savieo.com/zh

网站5：https://yout.com/


```
import urllib.parse

# 提示用户输入字符串
user_input = input("请输入字符串：")

# 对字符串进行URL编码
encoded_string = urllib.parse.quote(user_input)

# 将斜杠替换为%2F
encoded_string = encoded_string.replace('/', '%2F')

# 将每个%替换为%25
encoded_string = encoded_string.replace('%', '%25')

prefix_str = 'https://youtube4kdownloader.com/download/video/'

# 打印编码后的字符串
print("URL编码后的字符串（替换斜杠和百分号）：", prefix_str + encoded_string)
```


```
import requests
from bs4 import BeautifulSoup


import socks
import socket
import time

# 设置SOCKS5代理
socks.set_default_proxy(socks.SOCKS5, "127.0.0.1", 1080)
socket.socket = socks.socksocket


# 发送GET请求获取HTML代码
url = 'https://youtube4kdownloader.com/download/video/https%253A%252F%252Fyoutu.be%252FmAKsZ26SabQ'

headers = {
    "User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/91.0.4472.124 Safari/537.36",
    "Referer": "https://dlpanda.com/",
}

response = requests.get(url, headers=headers)
time.sleep(10)  # 等待8秒钟

html_code = response.text

# 将网页内容保存到文件
with open('downloaded_page.html', 'w', encoding='utf-8') as file:
    file.write(html_code)

print("网页已下载并保存到文件 downloaded_page.html")

print(html_code)

# 使用BeautifulSoup解析HTML代码
soup = BeautifulSoup(html_code, 'html.parser')

# 找到第一个tbody标签
tbody = soup.find('tbody')

# 找到满足条件的tr标签
target_tr = None
trs = tbody.find_all('tr')
for tr in trs:
    tds = tr.find_all('td')
    if len(tds) >= 5:
        if tds[0].text.strip() == '1080p' and tds[1].text.strip() == 'mp4':
            target_tr = tr
            break

# 提取href
if target_tr:
    href = target_tr.find_all('td')[4].a['href']
    print(href)
else:
    print("未找到符合条件的tr标签。")

```
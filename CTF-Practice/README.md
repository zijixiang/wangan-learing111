# CTF 练习 (CTF-Practice)

CTF（Capture The Flag）是一种网络安全竞赛形式，参赛者通过解决安全问题来获取 flag。本模块记录各类 CTF 题目的学习和解题过程。

## 📚 题目分类

### 🔴 Pwn（二进制漏洞利用）
利用程序中的缓冲区溢出、格式化字符串等二进制漏洞进行利用

**关键知识点**：
- 缓冲区溢出 (Buffer Overflow)
- 栈溢出、堆溢出
- ROP 链
- Shellcode 编写
- ASLR、DEP、PIE 保护机制绕过

**必备工具**：
- GDB - 调试工具
- Radare2 - 逆向工程
- pwntools - Python 库

---

### 🔵 Reverse（逆向工程）
通过分析二进制文件或程序，理解其逻辑并找到 flag

**关键知识点**：
- 汇编语言
- 反编译工具使用
- 程序流程分析
- 加密算法识别
- 虚拟机逆向

**必备工具**：
- IDA Pro / Ghidra - 反编译器
- OllyDbg - 调试器
- Strings - 字符串提取

---

### 🟢 Web（Web 安全）
通过 Web 应用程序的漏洞（如 XSS、SQL 注入等）获取 flag

**关键知识点**：
- XSS（跨站脚本攻击）
- CSRF（跨站请求伪造）
- SQL 注入
- 命令注入
- 文件上传漏洞
- 路径遍历
- 认证绕过

**必备工具**：
- Burp Suite - Web 渗透工具
- SQLmap - SQL 注入自动化
- 浏览器开发者工具

---

### 🟡 Crypto（密码学）
破解或分析加密的数据和密码算法

**关键知识点**：
- 对称加密 (AES、DES、3DES)
- 非对称加密 (RSA、ECC)
- 哈希函数 (MD5、SHA)
- 常见加密模式
- 弱密钥攻击
- 侧信道攻击

**必备工具**：
- Hashcat - 密码破解
- John The Ripper - 密码破解
- CyberChef - 密码分析

---

### 🟣 Forensics（取证）
通过分析文件、内存、磁盘等数据找到隐藏的 flag

**关键知识点**：
- 文件系统分析
- 内存取证
- 网络流量分析
- 隐写术
- 日志分析

**必备工具**：
- Wireshark - 网络流量分析
- Volatility - 内存取证
- Steghide - 隐写术
- ExifTool - 元数据提取

---

### 🔶 Misc（杂项）
不属于上述类别的题目，涉及多个领域的综合问题

**常见类型**：
- 社会工程学
- 脑筋急转弯
- 编码解码
- 隐写术
- 各领域综合

---

### 🟠 Steganography（隐写术）
从看似正常的文件中提取隐藏的信息或 flag

**关键知识点**：
- 图片隐写
- 音频隐写
- 视频隐写
- LSB（最低有效位）
- 数据隐藏技术

**必备工具**：
- Steghide - 隐写隐藏
- Stegsolve - 隐写分析
- Audacity - 音频分析

---

## 📝 解题模板

每道题目的解题记录建议按以下模板记录：

```markdown
# [题目名称]

**比赛**：[比赛名称]  
**难度**：[Easy/Medium/Hard]  
**分类**：[Pwn/Reverse/Web/Crypto/Forensics/Misc/Steganography]  

## 题目描述
[题目的详细描述]

## 解题思路
[你的解题思路和分析过程]

## 解题步骤

1. [第一步]
2. [第二步]
3. [第三步]

## 关键代码
\`\`\`python
# 你的解题代码
\`\`\`

## 获得的 Flag
\`flag{...}\`

## 学习收获
[这道题教会了你什么]
```

---

## 🎯 学习资源

### 在线平台
- **HackTheBox** - https://www.hackthebox.com/ (真实靶场)
- **TryHackMe** - https://tryhackme.com/ (交互式学习)
- **PicoCTF** - https://picoctf.org/ (初学者友好)
- **CTFtime** - https://ctftime.org/ (CTF 竞赛信息)

### 工具集合
- **Kali Linux** - 渗透测试发行版
- **Parrot Security OS** - 安全工具集
- **pwntools** - Python 库

### 学习资料
- [OWASP Top 10](https://owasp.org/Top10/)
- [LiveOverflow YouTube 频道](https://www.youtube.com/channel/UClcE-kVLm8RGB9GloDry04Q) - CTF 教程
- [Pwn.college](https://pwn.college/) - 专业 Pwn 学习

---

## 📋 我的 CTF 练习记录

### 已完成
- [ ] Pwn 基础题
- [ ] Reverse 基础题
- [ ] Web 基础题
- [ ] Crypto 基础题

### 进行中
- [ ] HackTheBox 机器
- [ ] PicoCTF 题目
- [ ] TryHackMe 学习路径

### 待完成
- [ ] 参加 CTF 竞赛
- [ ] 高难度题目

---

## 💡 CTF 竞赛建议

1. **系统学习** - 先掌握各个领域的基础知识
2. **动手实践** - 在线平台上做题目
3. **团队合作** - CTF 竞赛通常是团队形式
4. **记录过程** - 记录解题思路便于回顾
5. **持续学习** - CTF 覆盖广泛，不断学习新知识

---

**更新日期**：2026-05-05  
**维护者**：[@zijixiang](https://github.com/zijixiang)

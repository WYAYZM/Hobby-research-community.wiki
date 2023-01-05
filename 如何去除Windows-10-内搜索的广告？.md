# 如何去除Windows 10 内搜索的广告？

## 你需要用到如下命令

    reg add HKCU\Software\Policies\Microsoft\Windows\explorer /v DisableSearchBoxSuggestions /t reg_dword /d 1 /f
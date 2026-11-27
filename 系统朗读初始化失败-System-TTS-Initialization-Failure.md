# 提示「System TTS init failed: status=-1」怎么办？
# What should I do if “System TTS init failed: status=-1” appears?

这条报错表示系统语音引擎初始化失败。请先检查手机的系统语音引擎及其权限。

This error means the system text-to-speech engine failed to initialize. First, check your phone’s speech engine and its permissions.

## 检查步骤 / Steps

1. 打开手机系统设置，搜索「文字转语音」「文本转语音」或「TTS」。
2. 查看并记下「首选引擎」的名称。如果没有可用引擎，先安装并选中一个适用于当前设备的 TTS 引擎。
3. 在系统应用管理或权限管理中找到该语音引擎，检查是否有引擎所需的权限被拒绝，并按引擎提示授权。注意：检查的是语音引擎的权限，不是屏译的权限。
4. 返回文字转语音设置，点击「播放」或「聆听示例」；按提示完成首次设置或下载语音数据。如果仍然失败，尝试更新或更换引擎。
5. 系统测试正常后，重新打开屏译，进入「翻译设置」→「TTS 朗读」，点击「朗读测试」。

<!-- -->

1. Open your phone’s system settings and search for “Text-to-speech” or “TTS”.
2. Note the name of the Preferred engine. If no engine is available, install a compatible TTS engine and select it.
3. Find that speech engine in the system’s app management or permission settings. Check for denied permissions that the engine requires and grant them as prompted. Check the speech engine’s permissions, not Screen Translator’s.
4. Return to text-to-speech settings and tap Play or Listen to an example. Complete any initial setup or voice data downloads. If the test still fails, try updating or switching engines.
5. Once the system test works, reopen Screen Translator, go to Translation Settings → TTS, and tap Read Aloud Test.

## 各家 ROM 的设置入口 / Settings by ROM

以下为常见入口，名称和路径可能随版本变化。表中的「语音引擎」指上面记下的首选引擎；找不到时，请在系统设置中搜索，或在应用列表中开启显示系统应用。

These are common settings locations; names and paths vary by version. “Speech engine” below means the preferred engine noted above. If you cannot find it, search system settings or enable the option to show system apps in the app list.

| 系统 / ROM | 文字转语音设置 | 语音引擎权限管理 |
| --- | --- | --- |
| 小米 / Redmi / POCO | 「设置」→「更多设置」→「语言与输入法」→「文字转语音输出」；部分版本位于「无障碍」→「视觉」下。 | 「设置」→「应用设置」→「应用管理」→ 语音引擎 →「权限管理」，部分权限位于「其他权限」。 |
| OPPO / 一加 / realme | 「设置」→「其他设置」或「系统设置」→「无障碍」→「视觉」→「文字转语音设置」。 | 「设置」→「应用」→「应用管理」→ 语音引擎 →「权限」或「权限管理」。 |
| vivo / iQOO | 在系统设置中搜索「文字转语音」或「TTS」。 | 「设置」→「应用与权限」→「权限管理」→ 找到语音引擎；部分版本位于「安全与隐私」→「权限管理」。 |
| 华为 | 「设置」→「辅助功能」→「无障碍」→「文本转语音」。 | 「设置」→「应用和服务」→「权限管理」→ 找到语音引擎。 |
| 荣耀 | 「设置」→「辅助功能」→「无障碍」→「文本转语音」。 | 「设置」→「应用」→「应用管理」→ 语音引擎 →「权限」或「权限管理」。 |
| 三星 | 「设置」→「常规管理」→「文字转语音」。 | 「设置」→「应用程序」→ 语音引擎 →「权限」。 |

| ROM | Text-to-Speech Settings | Speech Engine Permissions |
| --- | --- | --- |
| Xiaomi / Redmi / POCO | Settings → Additional settings → Languages & input → Text-to-speech output; some versions use Accessibility → Vision. | Settings → Apps → Manage apps → speech engine → Permissions; some permissions appear under Other permissions. |
| OPPO / OnePlus / realme | Settings → Additional settings or System settings → Accessibility → Vision → Text-to-speech settings. | Settings → Apps → App management → speech engine → Permissions. |
| vivo / iQOO | Search system settings for “Text-to-speech” or “TTS”. | Settings → Apps & permissions → Permission management → find the speech engine; some versions use Security & privacy → Permission manager. |
| Huawei | Settings → Accessibility features → Accessibility → Text-to-speech. | Settings → Apps & services → Permissions → find the speech engine. |
| HONOR | Settings → Accessibility features → Accessibility → Text-to-speech. | Settings → Apps → App management → speech engine → Permissions. |
| Samsung | Settings → General management → Text-to-speech. | Settings → Apps → speech engine → Permissions. |
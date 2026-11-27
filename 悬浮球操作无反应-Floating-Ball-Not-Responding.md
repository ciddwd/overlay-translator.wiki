# 悬浮球操作没有反应怎么办？
# What if the floating ball doesn’t respond?

悬浮球显示正常，但无法点击、无法拖拽、无法长按时，可以选择以下任一方案：将不透明度设为 100%，或开启「兼容模式」后自由调整不透明度。

If the floating ball is visible but does not respond to taps, drags, or long presses, choose either option below: set opacity to 100%, or enable “Compatibility mode” to adjust opacity freely.

## 问题原因 / Cause

OriginOS 会根据悬浮窗口的透明度判断触摸是否穿透，导致降低不透明度后，悬浮球无法正常接收触摸操作。保持完全不透明，或开启「兼容模式」，可解决此问题。

OriginOS uses floating window opacity to determine whether touches pass through. Lowering opacity can prevent the floating ball from receiving touch input correctly. Keep the windows fully opaque, or enable “Compatibility mode” to resolve this issue.

## 报告机型和 OS 版本 / Reported Device and OS

iQOO Z10 Turbo+，OriginOS 6（Android 16）。

## 方案一：不透明度设为 100% / Option 1: Set Opacity to 100%

1. 打开屏译的「翻译设置」。
2. 将「悬浮窗样式」和「悬浮球样式」中的不透明度都设为 100%。
3. 点击「保存」，重新尝试点击、拖拽和长按悬浮球。

<!-- -->

1. Open Translation Settings in Screen Translator.
2. Set opacity to 100% in both Floating Window Style and Floating Ball Style.
3. Tap Save, then try tapping, dragging, and long-pressing the floating ball again.

## 方案二：开启兼容模式后自由调整不透明度 / Option 2: Enable Compatibility Mode to Adjust Opacity Freely

1. 在手机的「无障碍」设置中开启「屏译」服务。
2. 打开屏译的「翻译设置」，找到「悬浮按钮」，开启「兼容模式」。
3. 按需调整「悬浮窗样式」和「悬浮球样式」中的不透明度，点击「保存」。
4. 启动截屏服务。如果服务已经在运行，先停止再启动。

<!-- -->

1. In your phone’s Accessibility settings, enable the Screen Translator service.
2. Open Translation Settings in Screen Translator, find Floating Button, and turn on “Compatibility mode”.
3. Adjust opacity in Floating Window Style and Floating Ball Style as desired, then tap Save.
4. Start the capture service. If it is already running, stop and restart it.
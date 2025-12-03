# Feeder 视频总结规则

## 第一步：获取未读内容

- 打开 feeder.co 获取所有未读内容
- 用表格列出所有链接（基于页面快照或 network 接口）
- 排除掉 bilibili 视频（因为 Gemini 无法访问 bilibili）

## 第二步：使用 Gemini 总结视频

- 导航到 gemini.google.com
- **重要：不要使用 page.evaluate() 中的 DOM 事件来提交**，因为 Gemini 的输入框可能不响应模拟的键盘事件
- 使用 Playwright 原生方法逐个处理链接

## 第三步：逐个提交链接（推荐方式）

对于每个链接，按顺序执行以下操作：

1. 使用 `browser_type` 工具输入内容并提交：

   ```
   element: "Gemini input box"
   ref: [输入框的ref]
   text: "请用中文总结这个视频的主要内容：[链接]"
   submit: true
   ```

2. 使用 `browser_wait_for` 等待 Gemini 完成响应：

   - 对于短视频（Shorts）：等待 20-30 秒
   - 对于长视频：等待 45-60 秒

3. 处理完一个链接后，再处理下一个

## 第四步：批量等待（如果使用脚本方式）

如果必须使用 browser_run_code 批量处理，请注意：

1. **增加等待时间**：每个链接至少等待 30 秒（而不是 15 秒）
2. **使用 Playwright 原生方法**而不是 DOM 事件：

   ```javascript
   // 推荐方式：使用 Playwright 原生方法
   for (const link of links) {
     await page.fill('textarea, div[contenteditable="true"]', prompt);
     await page.keyboard.press("Enter");
     await page.waitForTimeout(30000); // 等待 30 秒
   }
   ```

3. **检测响应完成**（更可靠的方式）：
   ```javascript
   // 等待 "Stop response" 按钮消失，表示 Gemini 完成响应
   await page.waitForSelector('button:has-text("Stop")', {
     state: "hidden",
     timeout: 60000,
   });
   ```

## 注意事项

- 某些视频可能已被删除或设为私有，Gemini 会返回无法访问的提示
- 如果遇到 "Stopped by user" 错误，说明下一个请求发送太快，需要增加等待时间
- 建议每次处理不超过 10 个链接，避免 Gemini 会话过长导致问题

## 最后：汇总结果

- 拍摄最终快照，提取所有视频的总结内容
- 用 Markdown 格式整理并呈现给用户

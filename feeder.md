- 麻烦打开 feeder.co 获取所有未读和连接用表格列出来（基于 network 接口），排除掉 bilibili 视频
- 然后开一个 gemini 的 tab，基于 playwright 使用 browser_run_code 工具在浏览器中直接运行自动化脚本
- 脚本应该使用 page.evaluate() 在浏览器上下文中执行，每隔 15 秒自动向输入框输入一个链接并提交
- 不要创建本地文件，直接在浏览器中运行代码
- 不要手动一个一个操作，不要频繁拍快照，让脚本自动完成所有链接的处理
- 重要：运行脚本后，必须使用 browser_wait_for 等待足够的时间（至少 15 秒 × 链接数量），避免频繁拍快照消耗过多 token
- 脚本示例结构：
  ```javascript
  await page.evaluate(() => {
    const links = ['链接1', '链接2', ...];
    let currentIndex = 0;
    function submitNextLink() {
      if (currentIndex >= links.length) {
        console.log('所有链接已处理完成！');
        return;
      }
      const link = links[currentIndex];
      const inputBox = document.querySelector('div[contenteditable="true"]');
      if (inputBox) {
        inputBox.textContent = link;
        inputBox.dispatchEvent(new Event('input', { bubbles: true }));
        setTimeout(() => {
          inputBox.dispatchEvent(new KeyboardEvent('keydown', { key: 'Enter', code: 'Enter', keyCode: 13, bubbles: true }));
          currentIndex++;
          if (currentIndex < links.length) {
            setTimeout(submitNextLink, 15000);
          } else {
            console.log('全部完成！');
          }
        }, 500);
      }
    }
    submitNextLink();
  });
  ```


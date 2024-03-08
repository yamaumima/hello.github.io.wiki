* ``文本对齐（Align text）：可以选择左对齐（Left），右对齐（Right）和居中（Centered）；``
* ``多行文字（MultiLine）：多行文字；``
* ``自动横向滚动（Auto HScroll）：一般和单行文字联合使用；``
* ``竖直滚动（Vertical scoll）：一般和多行文字联合使用；``
* ``回车换行（Want return）：在多行文字中，缺省是按Ctrl+Enter换行。如果该属性连用的话，则可以直接按回车换行；``
* ``密码（Password）：使用“*”隐藏输入的文字；``
* ``只读（Read-only）：只允许拷贝文字，不允许输入和粘贴；``
* ``数字（Number）：只允许输入“0-9”之间的字符，字母和符号无法输入；``
* ``大写（Uppercase）：输入或者粘贴文字时，自动将小写英文字母转成大写；``
* ``小写（Lowercase）：输入或者粘贴文字时，自动将大写英文字母转成小写。``
* ``列表控件（List Control）：（主要设置Style分页）``
* ``列表视图（View）：大图标（Icon）、小图标（Small icon），简单列表（List）和详细列表（Report）；``
* ``排序方式（Sort）：使用不排序（None）、 由小到大排序（Ascending）和由大到小排序（Descending）；``
* ``单行选取（Single selection）：缺省同时可以选取多行，选中该属性后同时只能选中1行；``
* ``编辑表格（Edit Labels）：单击选中的表格或者按F2键可以编辑选中的表格；``
* ``没有列表头（No column header）：在多列显示时没有列表头；``
* ``不排序列表头（No sort header）：在多列显示时列表头是扁平的，单击时没有下陷的效果；``
<p>
2、SendMessage和PostMessage这两个函数消息的区别是：
a)返回值类型不同：两个函数的4个参数的意义是一样的，只有返回值类型不同（其实从数据上看他们一样是一个 32 位的数，只是意义不一样），LRESULT 表示的是消息被处理后的返回值，BOOL 表示的是消息是不是传递成功。<br>
b)PostMessage 是异步的，SendMessage 是同步的。PostMessage 只把消息放入窗口消息队列中，不管消息被处理后的结果就返回；而SendMessage等待消息被处理完了之后才返回。<br>
c)如果在同一个线程内，常常使用SendMessage发送消息时，速度快并能得到返回的消息处理结果。在不同线程或者进程之间，一般使用PostMessage 发送消息，把消息先放入目标窗口的消息队列中，然后由目标窗口通过消息循环自行派发处理。
</p>


| 主要成员                                               | 成员说明                                         |
| ------------------------------------------------------ | ------------------------------------------------ |
| `BOOL Create(DWORD dwStyle, const RECT& rect, CWnd* pParentWnd, UINT nID);` | 创建编辑控件，并将其窗口句柄保存在 `m_hWnd` 中  |
| `void Clear();`                                        | 清空编辑框中的文字                               |
| `void Copy();`                                         | 复制选中的文字到剪贴板中                         |
| `void Cut();`                                          | 剪切选中的文字到剪贴板中                         |
| `void Paste();`                                        | 将剪贴板内的文字粘贴到编辑框中                   |
| `BOOL Undo();`                                         | 撤销上一次操作                                   |
| `BOOL CanUndo() const;`                                | 是否可以撤销                                     |
| `void GetSel(int& nStartChar, int& nEndChar) const;`    | 获取被选中文字的起始位置                         |
| `DWORD GetSel() const;`                                | 获取被选中文字的起始位置                         |
| `void SetSel(int nStart, int nEnd, BOOL bNoScroll = FALSE);` | 设置被选中文字的起始位置                         |
| `void ReplaceSel(LPCTSTR lpszNewText, BOOL bCanUndo = FALSE);` | 用指定文字替换被选中的文字                       |
| `int GetLineCount() const;`                            | 获取多行编辑控件中的文字行数                     |
| `void SetModify(BOOL bModified = TRUE);`               | 设置或清除修改标记                               |
| `BOOL GetModify() const;`                              | 获取内容是否被修改的标记                         |


<table>
  <tr style="color: blue;">
    <th>主要成员</th>
    <th>成员说明</th>
  </tr>
  <tr style="color: green;">
    <td>BOOL Create(DWORD dwStyle, const RECT& rect, CWnd* pParentWnd, UINT nID);</td>
    <td>创建编辑控件，并将其窗口句柄保存在 m_hWnd 中</td>
  </tr>
  <tr style="color: blue;">
    <td>void Clear();</td>
    <td>清空编辑框中的文字</td>
  </tr>
  <tr style="color: green;">
    <td>void Copy();</td>
    <td>复制选中的文字到剪贴板中</td>
  </tr>
  <!-- 其他表格行 -->
</table>
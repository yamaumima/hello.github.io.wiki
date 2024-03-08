# 10、刷新函数：
# Invalidate和InvalidateRect:
# UpdateWindow:
# RedrawWindow:
# ScreenToClient和ClientToScreen:
# 二、等价关系：
# 1、IsChild与GetParent：
# 2、IsIconic与GetStyle()&WS_MINIMIZE:
# 3、IsZoomed与GetStyle()&WS_MAXIMIZE:
# 4、IsWindowVisible与GetStyle()&WS_VISIBLE:
# 5、SetDlgItemText与GetDlgItem(..)->SetWindowText

### # 1、DestroyWindow：摧毁窗口。
### # 2、Create和CreateEx：创建窗口，CreateEx创建时可以指定扩展风格。
### # 3、获取窗口句柄：
### # a)pWnd->m_hWnd：直接调用前最好判断一下指针是否为空。
### # b)operator HWND()：自动类型转换，将对象转换为句柄。
### # c)GetSafeHwnd()：可以避免的a方法，因为指针为空造成的软件崩溃。
### # 4、由句柄转为CWnd对象：
### # a)CWnd::FromHandle：生成一个临时性窗口类指针,只限于在当前函数内使用。
### # b)Attach和Detach：为一个CWnd对象嫁接和移除窗口句柄。
### # c)SubclassWindow和UnsubclassWindow：子类化和反子类化，还能通过子类接收窗口消息。
### # d)SubclassDlgItem：子类化指定ID对应的控件窗口，还能通过子类接收窗口消息。
### # 5、获取和设置窗口信息：
### # a)GetWindowText和SetWindowText：获取和设置窗口的标题文字。
### # b)GetStyle和ModifyStyle：获取和设置窗口的基础风格。
### # c)GetExStyle和ModifyStyleEx：获取和设置窗口的扩展风格
### # 6、计时器：
### # a)SetTimer:设置计时器
### # b)KillTimer:清除计时器
### # 7、窗口操作：
### # a)ShowWindow:改变窗口显示状态，包括最大化最小化和隐藏等等。
### # b)EnableWindow:激活或者禁用窗口
### # c)MoveWindow:移动窗口(父窗口基于坐标系是屏幕坐标系，如果是子窗口坐标系是父窗口的客户区)
### # d)CenterWindow:居中窗口
### # e)SetWindowPos:可以同时对窗口的x,y,z轴方向进行修改，常用于前端显示功能的开发。
### # （如果是子窗口沿着z轴方向调整层叠顺序，如果是父窗口主要用于调整前端显示）
### # f)BringWindowToTop:不但可以再xy轴方向移动窗口，而且在z轴方向也可以移动
### # g)SetForegroundWindow：将任务栏内的一个主窗口推到前台
### # （对主窗口BringWindowToTop也能起到同样的功能）
### # h)SetActiveWindow:在同一进程内所有窗口中的一个窗口设置为激活状态。
### # i)FlashWindow:
### # 8、窗口状态：
### # a)IsWindowVisible:判断窗口是否可见或被隐藏。
### # b)IsIconic:判断是否最小化
### # c)IsZoomed:判断是否最大化
### # d)IsWindowEnabled:判断窗口是激活或者禁用状态。
### # e)GetWindowRect:获取以屏幕坐标系为基础的窗口矩形区域。
### # f)GetClientRect:获取以对象关联的以其客户区为基础的客户区矩形区域。（left和top必然是0)
### # g)GetTopWindow：获取当前父窗口内所有子窗口中最底（top）的子窗口。
### # h)GetForegroundWindow：获取任务栏内目前正在前台的一个主窗口。
### # i)GetActiveWindow:在同一进程内所有窗口中处于激活状态的窗口。
### # 9、窗口关系：
### # a)GetDlgItem:根据ID获取一个子窗口的对象地址（包含窗口句柄）
### # b)GetDlgItemText和SetDlgItemText:根据ID获取或设置一个子窗口标题文字
### # c)GetDlgItemInt和SetDlgItemInt:根据ID获取或设置一个子窗口内显示的数字
### # d)SetDlgCtrlID和GetDlgCtrlID:根据窗口对象内的句柄获取或设置该窗口的ID。
### # e)GetParent和IsChild:求出父窗口和判断一个窗口是否为子窗口
### # f)GetWindow:
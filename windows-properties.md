
# 三、对话框关闭过程消息：
# 1、WM_SYSCOMMAND：管理所有系统菜单和系统按钮消息
# 包括通过最大化、最小化、移动、大小和关闭等
# 2、WM_CLOSE：是WM_SYSCOMMAND消息的一个专用关闭的分支
# 在此消息处理过程可以取消本次关闭任务
# 3、IDCANCEL按钮消息：不但用于按钮回调消息，也是系统按钮关闭窗口的回调
# 执行真正关闭对话框函数EndDialog，在此消息处理过程可以取消本次关闭任务
# 4、WM_DESTROY：通用窗口销毁消息
# 窗口已经在屏幕中消失了，但是自身窗口和窗口内的控件都还可以调用
# 在此消息处理过程可以取消本次关闭任务

# 四、非模式对话框：
# 1、在调用EndDialog函数关闭时，非模式对话框只是隐藏没有真正关闭；
# 2、在调用DestroyWindow函数关闭时，只是隐藏没有真正关闭；
# 3、DestroyWindow函数时通用摧毁窗口的函数，适用于对话框、控件、框架和视图等。
# 五、CWnd成员函数：
# 1、DestroyWindow
# 2、Create和CreateEx
# 3、获取窗口句柄：
# a)pWnd->m_hWnd：直接调用前最好判断一下指针是否为空。
# b)operator HWND()：自动类型转换，将对象转换为句柄。
# c)GetSafeHwnd()：可以避免的一种方法，因为指针为空造成的软件崩溃。

# 五、通用窗口风格：
# #define WS_OVERLAPPED       0x00000000L
# #define WS_POPUP            0x80000000L
# #define WS_CHILD            0x40000000L
# #define WS_MINIMIZE         0x20000000L //一般适用于主窗口
# #define WS_VISIBLE          0x10000000L
# #define WS_DISABLED         0x08000000L
# #define WS_CLIPSIBLINGS     0x04000000L
# #define WS_CLIPCHILDREN     0x02000000L
# #define WS_MAXIMIZE         0x01000000L //一般适用于主窗口
# #define WS_CAPTION          0x00C00000L     //一般适用于主窗口 
# /* WS_BORDER | WS_DLGFRAME  */
# #define WS_BORDER           0x00800000L
# #define WS_DLGFRAME         0x00400000L //一般适用于主窗口 
# #define WS_VSCROLL          0x00200000L
# #define WS_HSCROLL          0x00100000L
# #define WS_SYSMENU          0x00080000L
# #define WS_THICKFRAME       0x00040000L
# #define WS_GROUP            0x00020000L
# #define WS_TABSTOP          0x00010000L

# #define WS_MINIMIZEBOX      0x00020000L
# #define WS_MAXIMIZEBOX      0x00010000L


# #define WS_TILED            WS_OVERLAPPED
# #define WS_ICONIC           WS_MINIMIZE
# #define WS_SIZEBOX          WS_THICKFRAME
# #define WS_TILEDWINDOW      WS_OVERLAPPEDWINDOW
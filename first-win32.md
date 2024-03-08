```cpp
#include "stdafx.h"
#include "resource.h"
#include <stdio.h>
//MB_ Message Box
/*
	HWND hWnd = ::FindWindow(NULL,"无标题 - 记事本");
	int nRet = MessageBox(hWnd,"这是我开发的第一个Windows软件！","温馨提示",
		MB_OKCANCEL|MB_ICONHAND);
	if(nRet==IDOK)
		MessageBox(hWnd,"你点击了OK按钮","返回值",0);
	if(nRet == IDCANCEL)
		MessageBox(hWnd,"你点击了Cancel按钮","返回值",0);

*/
//一个消息是来自于一个事件，包括鼠标单击双击，键盘输入等等。
//消息=消息号码+附带数据
//1、简单重定义Windows变量
//BOOL(TRUE FALSE)
//INT UINT (32位,4字节)
//LONG DWORD(32位,4字节)
//LPARAM WPARAM(32位,4字节)
//SHORT WORD(16位,2字节)
//LPSTR LPCSTR(字符串指针，可写和只读)
//CHAR* 和CONST CHAR *
//2、句柄类型
//HANDLE of Windows =>HWND
//HANDLE of Instance =>HINSTANCE
//HANDLE of Icon =>HICON 
//3、结构体类型
//POINT,SIZE,RECT
BOOL CALLBACK LoginProc(
  HWND hwndDlg,  // handle to dialog box
  UINT uMsg,     // message
  WPARAM wParam, // first message parameter
  LPARAM lParam  // second message parameter
)
{
	char s[256];
	sprintf(s,"LoginProc uMsg=%d,wParam=%d,lParam=%d\n",uMsg,wParam,lParam);
	OutputDebugString(s);
	switch(uMsg)
	{
	case WM_COMMAND:
		{
			switch(LOWORD(wParam))
			{
			case IDCANCEL:
				EndDialog(hwndDlg,IDCANCEL);
				return TRUE;
			case IDOK:
				{
					char sName[20];
					char sPass[20];
					GetDlgItemText(hwndDlg,IDC_NAME,sName,sizeof(sName));
					GetDlgItemText(hwndDlg,IDC_PASS,sPass,sizeof(sName));
					if(0==strcmp("admin",sName) && 0==strcmp("123456",sPass))
						EndDialog(hwndDlg,IDOK);
					else
					{
						MessageBox(hwndDlg,"用户名或密码错误","提示",MB_OK);

					}
					return TRUE;
				}
			}
		}

	}
	return FALSE;
}

BOOL CALLBACK MainProc(
  HWND hwndDlg,  // handle to dialog box
  UINT uMsg,     // message
  WPARAM wParam, // first message parameter
  LPARAM lParam  // second message parameter
)
{
	//调试语句
	char s[256];
	sprintf(s,"消息的号码uMsg=%d,wParam=%d,lParam=%d\n",uMsg,wParam,lParam);
	OutputDebugString(s);
	if(WM_DROPFILES==uMsg)
	{
		MessageBox(hwndDlg,"你拖入了文件","提示",0);
		return FALSE;
	}
	if(WM_COMMAND==uMsg)
	{
		if(LOWORD(wParam)==IDCANCEL)
		{
			EndDialog(hwndDlg,IDCANCEL);
			return TRUE;
		}
		if(LOWORD(wParam)==IDOK)
		{
			int nLeft = GetDlgItemInt(hwndDlg,IDC_LEFT,NULL,TRUE);
			int nRight = GetDlgItemInt(hwndDlg,IDC_RIGHT,NULL,TRUE);
			int nResult = nLeft+nRight;
			SetDlgItemInt(hwndDlg,IDC_RESULT,nResult,TRUE);
			return TRUE;
		}

	}
	return FALSE;
}

int APIENTRY WinMain(HINSTANCE hInstance,
                     HINSTANCE hPrevInstance,
                     LPSTR     lpCmdLine,
                     int       nCmdShow)
{
	int nRet = DialogBox(hInstance,(LPCSTR)IDD_LOGIN_DLG,NULL,LoginProc);
	if(nRet == IDCANCEL)
		return -1;
	DialogBox(hInstance,(LPCSTR)IDD_MAIN_DLG,NULL,MainProc);
	return 0;
}
```
![image](https://github.com/yamaumima/hello.github.io/assets/126151105/393a1e08-bc68-42e3-b90d-2d60265f2aa7)

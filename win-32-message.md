```cpp
#include "stdafx.h"
#include "resource.h"
#include <stdio.h>
#define UM_TEST WM_USER+10

BOOL CALLBACK theProc(
  HWND hwndDlg,  // handle to dialog box
  UINT uMsg,     // message
  WPARAM wParam, // first message parameter
  LPARAM lParam  // second message parameter
)
{
	switch(uMsg)
	{
	case UM_TEST:
		{
		char s[100];
		sprintf(s,"wParam=%d,lParam=%d",wParam,lParam);
		MessageBox(hwndDlg,s,"测试非系统消息",0);
		}
		return 0;
	case WM_INITDIALOG://当对话框还没显示出来时，准备工作
		MoveWindow(hwndDlg,300,250,400,300,FALSE);
		SetWindowText(hwndDlg,"测试窗口标题");
		return TRUE;
	case WM_COMMAND:
		switch(LOWORD(wParam))
		{
		case IDOK:
		case IDCANCEL:
			EndDialog(hwndDlg,LOWORD(wParam));
			return TRUE;
		case IDC_BUTTON1:
			{//1-WM_USER-1 (1-0x3ff)
				//HWND hWnd = FindWindow("NotePAd",NULL);//只负责查找主窗口
				//LRESULT nRet = SendMessage(hwndDlg,WM_LBUTTONDOWN,MK_LBUTTON,0x00230054);
				LRESULT nRet = SendMessage(hwndDlg,WM_LBUTTONDOWN,MK_LBUTTON,0x00230054);
				int nTest = nRet;
			}
			return TRUE;
		case IDC_BUTTON2:
			{//WM_USER-0x7FFF
				int nRet = SendMessage(hwndDlg,UM_TEST,123,456);
				int nTest = nRet;
			}
			return TRUE;
		}
		break;
	case WM_LBUTTONDOWN:
		{
			int x = LOWORD(lParam);  
			int y = HIWORD(lParam);
			char s[200];
			sprintf(s,"x=%d,y=%d",x,y);
			MessageBox(hwndDlg,s,"提示",0);
		}
		return TRUE;
	case WM_MOUSEMOVE:
		{
			int x = LOWORD(lParam);  
			int y = HIWORD(lParam);
			char s[200];
			sprintf(s,"x=%d,y=%d",x,y);
			SetWindowText(hwndDlg,s);
		}
		return TRUE;
	case WM_PAINT://绘图消息
		OutputDebugString("绘图消息来临\n");
		PAINTSTRUCT ps;
		HDC hdc = BeginPaint(hwndDlg,&ps);
		Ellipse(hdc,0,0,300,200);

		EndPaint(hwndDlg,&ps);
		return TRUE;
	}
	return FALSE;
}


int APIENTRY WinMain(HINSTANCE hInstance,
                     HINSTANCE hPrevInstance,
                     LPSTR     lpCmdLine,
                     int       nCmdShow)
{
	int nRet = DialogBox(hInstance,(LPCTSTR)IDD_MAIN_DLG,NULL,theProc);
	return 0;
}
```

![image](https://github.com/yamaumima/hello.github.io/assets/126151105/5e72a027-dc71-453e-baee-a46001aab9ab)


```cpp
#include "stdafx.h"
#include "resource.h"
#include <stdio.h>

void ScreenToClient(HWND hWnd,LPRECT pRect)
{
	LPPOINT p = (LPPOINT)pRect;
	ScreenToClient(hWnd,p);
	++p;
	ScreenToClient(hWnd,p);

}
BOOL CALLBACK DialogProc(
  HWND hwndDlg,  // handle to dialog box
  UINT uMsg,     // message
  WPARAM wParam, // first message parameter
  LPARAM lParam  // second message parameter
)
{
	switch(uMsg)
	{
	case WM_NCPAINT:
		{
		RECT rect;
		GetWindowRect(hwndDlg,&rect);
		HDC hDC = GetWindowDC(hwndDlg);
	//	Rectangle(hDC,0,0,rect.right - rect.left,rect.bottom-rect.top);
		//由屏幕坐标系的rect转化为非客户区坐标系的rect
		rect.right -= rect.left;
		rect.left -= rect.left;
		rect.bottom -= rect.top;
		rect.top -= rect.top;
		Rectangle(hDC,rect.left,rect.top,rect.right ,rect.bottom);
		ReleaseDC(hwndDlg,hDC);
		return TRUE;
		}
	case WM_LBUTTONDOWN:
		{
//		HDC hDC = GetDC(hwndDlg);//管理到整个窗口的客户区区域
			//客户区坐标系,(0,0)在客户区的左上角
		HDC hDC = GetWindowDC(hwndDlg);//管理到整个窗口的包括非客户区整个窗口
		//非客户区坐标系，(0,0)在整个窗口的左上角

	//	HDC hDC =GetWindowDC(NULL);//管理到整个屏幕的整个左上角到右下角
		//屏幕坐标系,(0,0)在整个屏幕的左上角
		Rectangle(hDC,0,0,1024,768);
		ReleaseDC(hwndDlg,hDC);
		return TRUE;
		}
	case WM_COMMAND:
		{
		switch(LOWORD(wParam))
		{
		case IDCANCEL:
			EndDialog(hwndDlg,IDCANCEL);
			return TRUE;
		}
		return TRUE;
		}
	case WM_SETCURSOR:
		{
			HWND hOK = GetDlgItem(hwndDlg,IDOK);
			if((HWND)wParam != hOK)
				return FALSE;
			//MessageBox(hwndDlg,"OK","提示",0);
			RECT rect,rt;
			GetClientRect(hwndDlg,&rt);
			GetWindowRect(hOK,&rect);
			ScreenToClient(hwndDlg,&rect);
			char s[200];
			sprintf(s,"%d,%d,%d,%d",rect.left,rect.top,
				rect.right,rect.bottom);
			int nWidth = rect.right-rect.left;

			rect.left += nWidth;
			rect.right += nWidth;
			if(rect.right > rt.right)
			{
				rect.left = 0;
				rect.right = nWidth;
			}

			char s1[200];
			sprintf(s1,"%d,%d,%d,%d",rect.left,rect.top,
				rect.right,rect.bottom);
			strcat(s,"前，后:");
			strcat(s,s1);
			SetWindowText(hwndDlg,s);

			MoveWindow(hOK,rect.left,rect.top,nWidth,rect.bottom -rect.top,TRUE);
			return TRUE;
		}
	case WM_PAINT:
		{
			PAINTSTRUCT ps;
			HDC hDC = BeginPaint(hwndDlg,&ps);
			COLORREF col = RGB(11,123,255);
			int r = GetRValue(col);
			int g = GetGValue(col);
			int b = GetBValue(col);
			RECT rect;
			GetClientRect(hwndDlg,&rect);
			Rectangle(hDC,0,0,rect.right,rect.bottom);
			SetTextColor(hDC,col);
			SetBkMode(hDC,TRANSPARENT);
			TextOut(hDC,10,60,"测试",4);
			EndPaint(hwndDlg,&ps);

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
	DialogBox(hInstance,(LPCTSTR)IDD_TEST_DLG,NULL,DialogProc);
	return 0;
}

#include "stdafx.h"
#include <stdio.h>

BOOL CALLBACK DialogProc(
  HWND hwndDlg,  // handle to dialog box
  UINT uMsg,     // message
  WPARAM wParam, // first message parameter
  LPARAM lParam  // second message parameter
)
{
	switch(uMsg)
	{
	case WM_COMMAND:
		switch(LOWORD(wParam))
		{
		case IDCANCEL:
			EndDialog(hwndDlg,IDCANCEL);
			return TRUE;
		}
		return TRUE;
	case WM_NCPAINT:
		{
		HDC hDC = GetWindowDC(hwndDlg);
		RECT rect;
		GetWindowRect(hwndDlg,&rect);
		Rectangle(hDC,0,0,rect.right-rect.left,rect.bottom -rect.top);
		char str[200];
		sprintf(str,"非客户区绘图：(%d,%d,%d,%d)",
			rect.left,rect.top,rect.right,rect.bottom);
		TextOut(hDC,5,5,str,strlen(str));
		ReleaseDC(hwndDlg,hDC);
		}
		return TRUE;
	case WM_PAINT:
		{//标准绘图
		PAINTSTRUCT ps;
		HDC hDC = BeginPaint(hwndDlg,&ps);
	//	Ellipse(hDC,0,0,300,200);
		Rectangle(hDC,0,0,40,40);
		Rectangle(hDC,80,80,120,120);
		MoveToEx(hDC,20,20,NULL);
		LineTo(hDC,100,100);
		EndPaint(hwndDlg,&ps);
		return TRUE;
		}
	case WM_LBUTTONDOWN:
		{//临时客户区绘图
		int x = LOWORD(lParam);
		int y = HIWORD(lParam);
		HDC hDC = GetDC(hwndDlg);
		Ellipse(hDC,x-15,y-15,x+15,y+15);
		ReleaseDC(hwndDlg,hDC);
		}
		return TRUE;
	case WM_MOUSEMOVE:
		{
		int x = LOWORD(lParam);
		int y = HIWORD(lParam);
		HDC hDC = GetDC(hwndDlg);
		Ellipse(hDC,x-2,y-2,x+2,y+2);
		ReleaseDC(hwndDlg,hDC);

		}
		return TRUE;
	case WM_MOVE:
		{
			SendMessage(hwndDlg,WM_NCPAINT,0,0);
			InvalidateRect(hwndDlg,NULL,TRUE);
		}
	}
	return FALSE;
}

int APIENTRY WinMain(HINSTANCE hInstance,
                     HINSTANCE hPrevInstance,
                     LPSTR     lpCmdLine,
                     int       nCmdShow)
{
	DialogBox(hInstance,(LPCTSTR)IDD_TEST_DLG,NULL,DialogProc);
	return 0;
}
```
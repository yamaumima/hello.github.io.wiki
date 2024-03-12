```cpp
// MainWnd.cpp : implementation file
//

#include "stdafx.h"
#include "Gm.h"
#include "MainWnd.h"
#include "MemDC.h"

#ifdef _DEBUG
#define new DEBUG_NEW
#undef THIS_FILE
static char THIS_FILE[] = __FILE__;
#endif

/////////////////////////////////////////////////////////////////////////////
// CMainWnd

CMainWnd::CMainWnd()
{
}

CMainWnd::~CMainWnd()
{
}


BEGIN_MESSAGE_MAP(CMainWnd, CWnd)
	//{{AFX_MSG_MAP(CMainWnd)
	ON_WM_ERASEBKGND()
	ON_WM_SIZE()
	ON_COMMAND(ID_APP_EXIT, OnAppExit)
	ON_WM_DESTROY()
	ON_WM_CREATE()
	ON_COMMAND(ID_HELP_ABOUT, OnHelpAbout)
	ON_COMMAND(ID_FILE_OPEN, OnFileOpen)
	//}}AFX_MSG_MAP
END_MESSAGE_MAP()


/////////////////////////////////////////////////////////////////////////////
// CMainWnd message handlers
BOOL CMainWnd::OnEraseBkgnd(CDC* pDC) 
{
	CRect rect;
	GetClientRect(rect);
	CMemDC dc(IDB_BACK);
	pDC ->SetStretchBltMode(COLORONCOLOR);
	pDC ->StretchBlt(0,0,rect.Width(),rect.Height(),&dc,0,0,dc.Width(),dc.Height(),SRCCOPY);
	//pDC ->FillSolidRect(rect,GetSysColor( COLOR_BTNSHADOW))
	return TRUE;//CWnd::OnEraseBkgnd(pDC);
}

void CMainWnd::OnSize(UINT nType, int cx, int cy) 
{
	CWnd::OnSize(nType, cx, cy);
	
	Invalidate(TRUE);	
}

void CMainWnd::OnAppExit() 
{
	PostMessage(WM_CLOSE);
	//DestroyWindow();
}

void CMainWnd::OnDestroy() 
{//早，父窗口句柄存在，子窗口都还可以操作
	CWnd::OnDestroy();
	
}

void CMainWnd::PostNcDestroy() 
{//晚，父窗口句柄不存在，子窗口都被销毁了
	CWnd::PostNcDestroy();
	delete this;	
}

int CMainWnd::OnCreate(LPCREATESTRUCT lpCreateStruct) 
{
	if (CWnd::OnCreate(lpCreateStruct) == -1)
		return -1;
	HMENU hMenu = LoadMenu(AfxGetInstanceHandle(),(LPCSTR)IDR_MAIN);
	::SetMenu(m_hWnd,hMenu);
	
	return 0;
}

void CMainWnd::OnHelpAbout() 
{
	AfxMessageBox("欢迎使用本软件 v1.0\n 版权使用 2014-2020");	
}

void CMainWnd::OnFileOpen() 
{
	CFileDialog dlg(TRUE);	
	dlg.DoModal();
}

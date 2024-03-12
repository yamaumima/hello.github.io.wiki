```
// TestBtn.cpp : implementation file
//

#include "stdafx.h"
#include "Bt.h"
#include "TestBtn.h"

#ifdef _DEBUG
#define new DEBUG_NEW
#undef THIS_FILE
static char THIS_FILE[] = __FILE__;
#endif

/////////////////////////////////////////////////////////////////////////////
// CTestBtn

CTestBtn::CTestBtn()
{
	m_bPress = FALSE;
	m_bLeave = FALSE;
	m_bTrack = FALSE;
	m_pFont = NULL;
	RegisterWnd();
}

CTestBtn::~CTestBtn()
{
}


BEGIN_MESSAGE_MAP(CTestBtn, CWnd)
	//{{AFX_MSG_MAP(CTestBtn)
	ON_WM_ERASEBKGND()
	ON_WM_LBUTTONDOWN()
	ON_WM_MOUSEMOVE()
	ON_WM_PAINT()
	ON_WM_LBUTTONUP()
	ON_WM_KILLFOCUS()
	ON_WM_SETFOCUS()
	//}}AFX_MSG_MAP
END_MESSAGE_MAP()


/////////////////////////////////////////////////////////////////////////////
// CTestBtn message handlers

BOOL CTestBtn::OnEraseBkgnd(CDC* pDC) 
{
	return TRUE;
}

void CTestBtn::OnLButtonUp(UINT nFlags, CPoint point) 
{
	if(m_bPress)
	{
		m_bPress = FALSE;
 		Invalidate(FALSE);
		CRect rect;
		GetClientRect(rect);
		if(rect.PtInRect(point))
		{
			UINT nID = GetDlgCtrlID();
			GetParent() ->PostMessage(WM_COMMAND,nID);
		}

	}
	CWnd::OnLButtonUp(nFlags, point);
	ReleaseCapture();
	TRACE("OnLButtonUp\n");

}

void CTestBtn::OnLButtonDown(UINT nFlags, CPoint point) 
{
	SetFocus();
	m_bPress = TRUE;
	Invalidate(FALSE);
	TRACE("OnLButtonDown\n");
	CWnd::OnLButtonDown(nFlags, point);
}

void CTestBtn::OnMouseMove(UINT nFlags, CPoint point) 
{
	CRect rect;
	GetClientRect(rect);
	if(rect.PtInRect(point))
	{
		if(m_bLeave)
		{
			m_bLeave = FALSE;
			Invalidate(FALSE);
		}
		if(GetCapture() != this)
			SetCapture();
		if(!m_bTrack)
		{
			m_bTrack = TRUE;
			Invalidate(FALSE);
		}
	}
	else
	{
		if(m_bTrack)
		{
			m_bTrack = FALSE;
			Invalidate(FALSE);
		}
		if(nFlags & MK_LBUTTON)
		{
			if(!m_bLeave)
			{
				m_bLeave = TRUE;
				Invalidate(FALSE);
			}
		}
		else
			ReleaseCapture();
	}
	TRACE("x=%d,y=%d\n",point.x,point.y);
	CWnd::OnMouseMove(nFlags, point);
}
#ifndef COLOR_GRADIENTINACTIVECAPTION   
#define COLOR_GRADIENTINACTIVECAPTION   28
#endif
#ifndef COLOR_HOTLIGHT                  
#define COLOR_HOTLIGHT                  26
#endif
void CTestBtn::OnPaint() 
{
	CPaintDC dc(this); // device context for painting
	CRect rect,rc;
	GetClientRect(rect);
	if(m_bTrack)
	{
		dc.SetTextColor(GetSysColor(COLOR_HOTLIGHT));
		dc.FillSolidRect(rect,GetSysColor(COLOR_GRADIENTINACTIVECAPTION));
	}
	else
	{
		dc.FillSolidRect(rect,GetSysColor(COLOR_BTNFACE));
	}

	rc = rect;
	if(m_bPress && !m_bLeave)
	{
		rc.OffsetRect(1,1);
		dc.DrawEdge(rect,EDGE_SUNKEN,BF_RECT);
	}
	else
		dc.DrawEdge(rect,EDGE_RAISED,BF_RECT);
	CString str;
	GetWindowText(str);
	dc.SetBkMode(TRANSPARENT);
	CFont* pFont = GetFont();
	if(pFont)
		dc.SelectObject(pFont);
	dc.DrawText(str,rc,DT_CENTER|DT_VCENTER|DT_SINGLELINE);
	if(GetFocus() == this)
	{
		rc.DeflateRect(4,4);
		dc.DrawFocusRect(rc);
	}
}

void CTestBtn::OnKillFocus(CWnd* pNewWnd) 
{
	CWnd::OnKillFocus(pNewWnd);
	m_bTrack = FALSE;
	Invalidate(FALSE);	
}

void CTestBtn::OnSetFocus(CWnd* pOldWnd) 
{
	CWnd::OnSetFocus(pOldWnd);

	Invalidate(FALSE);	
	
}

BOOL CTestBtn::Create(LPCTSTR szCaption, DWORD dwStyle, const RECT &rect, CWnd *pParentWnd, UINT nID)
{
	return CWnd::Create("TEST_BTN",szCaption,dwStyle|WS_CHILD,rect,pParentWnd,nID);
}
#ifndef IDC_HAND            
#define IDC_HAND            MAKEINTRESOURCE(32649)
#endif
void CTestBtn::RegisterWnd()
{
	WNDCLASS wc = {CS_DBLCLKS|CS_HREDRAW|CS_VREDRAW,::DefWindowProc};
	wc.hCursor = AfxGetApp() ->LoadStandardCursor(IDC_HAND);
	wc.lpszClassName = "TEST_BTN";
	AfxRegisterClass(&wc);
}
// TestBtn.cpp : implementation file
//

#include "stdafx.h"
#include "Bt.h"
#include "TestBtn.h"

#ifdef _DEBUG
#define new DEBUG_NEW
#undef THIS_FILE
static char THIS_FILE[] = __FILE__;
#endif

/////////////////////////////////////////////////////////////////////////////
// CTestBtn

CTestBtn::CTestBtn()
{
	m_bPress = FALSE;
	m_bLeave = FALSE;
	m_bTrack = FALSE;
	m_pFont = NULL;
	RegisterWnd();
}

CTestBtn::~CTestBtn()
{
}


BEGIN_MESSAGE_MAP(CTestBtn, CWnd)
	//{{AFX_MSG_MAP(CTestBtn)
	ON_WM_ERASEBKGND()
	ON_WM_LBUTTONDOWN()
	ON_WM_MOUSEMOVE()
	ON_WM_PAINT()
	ON_WM_LBUTTONUP()
	ON_WM_KILLFOCUS()
	ON_WM_SETFOCUS()
	//}}AFX_MSG_MAP
END_MESSAGE_MAP()


/////////////////////////////////////////////////////////////////////////////
// CTestBtn message handlers

BOOL CTestBtn::OnEraseBkgnd(CDC* pDC) 
{
	return TRUE;
}

void CTestBtn::OnLButtonUp(UINT nFlags, CPoint point) 
{
	if(m_bPress)
	{
		m_bPress = FALSE;
 		Invalidate(FALSE);
		CRect rect;
		GetClientRect(rect);
		if(rect.PtInRect(point))
		{
			UINT nID = GetDlgCtrlID();
			GetParent() ->PostMessage(WM_COMMAND,nID);
		}

	}
	CWnd::OnLButtonUp(nFlags, point);
	ReleaseCapture();
	TRACE("OnLButtonUp\n");

}

void CTestBtn::OnLButtonDown(UINT nFlags, CPoint point) 
{
	SetFocus();
	m_bPress = TRUE;
	Invalidate(FALSE);
	TRACE("OnLButtonDown\n");
	CWnd::OnLButtonDown(nFlags, point);
}

void CTestBtn::OnMouseMove(UINT nFlags, CPoint point) 
{
	CRect rect;
	GetClientRect(rect);
	if(rect.PtInRect(point))
	{
		if(m_bLeave)
		{
			m_bLeave = FALSE;
			Invalidate(FALSE);
		}
		if(GetCapture() != this)
			SetCapture();
		if(!m_bTrack)
		{
			m_bTrack = TRUE;
			Invalidate(FALSE);
		}
	}
	else
	{
		if(m_bTrack)
		{
			m_bTrack = FALSE;
			Invalidate(FALSE);
		}
		if(nFlags & MK_LBUTTON)
		{
			if(!m_bLeave)
			{
				m_bLeave = TRUE;
				Invalidate(FALSE);
			}
		}
		else
			ReleaseCapture();
	}
	TRACE("x=%d,y=%d\n",point.x,point.y);
	CWnd::OnMouseMove(nFlags, point);
}
#ifndef COLOR_GRADIENTINACTIVECAPTION   
#define COLOR_GRADIENTINACTIVECAPTION   28
#endif
#ifndef COLOR_HOTLIGHT                  
#define COLOR_HOTLIGHT                  26
#endif
void CTestBtn::OnPaint() 
{
	CPaintDC dc(this); // device context for painting
	CRect rect,rc;
	GetClientRect(rect);
	if(m_bTrack)
	{
		dc.SetTextColor(GetSysColor(COLOR_HOTLIGHT));
		dc.FillSolidRect(rect,GetSysColor(COLOR_GRADIENTINACTIVECAPTION));
	}
	else
	{
		dc.FillSolidRect(rect,GetSysColor(COLOR_BTNFACE));
	}

	rc = rect;
	if(m_bPress && !m_bLeave)
	{
		rc.OffsetRect(1,1);
		dc.DrawEdge(rect,EDGE_SUNKEN,BF_RECT);
	}
	else
		dc.DrawEdge(rect,EDGE_RAISED,BF_RECT);
	CString str;
	GetWindowText(str);
	dc.SetBkMode(TRANSPARENT);
	CFont* pFont = GetFont();
	if(pFont)
		dc.SelectObject(pFont);
	dc.DrawText(str,rc,DT_CENTER|DT_VCENTER|DT_SINGLELINE);
	if(GetFocus() == this)
	{
		rc.DeflateRect(4,4);
		dc.DrawFocusRect(rc);
	}
}

void CTestBtn::OnKillFocus(CWnd* pNewWnd) 
{
	CWnd::OnKillFocus(pNewWnd);
	m_bTrack = FALSE;
	Invalidate(FALSE);	
}

void CTestBtn::OnSetFocus(CWnd* pOldWnd) 
{
	CWnd::OnSetFocus(pOldWnd);

	Invalidate(FALSE);	
	
}

BOOL CTestBtn::Create(LPCTSTR szCaption, DWORD dwStyle, const RECT &rect, CWnd *pParentWnd, UINT nID)
{
	return CWnd::Create("TEST_BTN",szCaption,dwStyle|WS_CHILD,rect,pParentWnd,nID);
}
#ifndef IDC_HAND            
#define IDC_HAND            MAKEINTRESOURCE(32649)
#endif
void CTestBtn::RegisterWnd()
{
	WNDCLASS wc = {CS_DBLCLKS|CS_HREDRAW|CS_VREDRAW,::DefWindowProc};
	wc.hCursor = AfxGetApp() ->LoadStandardCursor(IDC_HAND);
	wc.lpszClassName = "TEST_BTN";
	AfxRegisterClass(&wc);
}
// TestTab.cpp : implementation file
//

#include "stdafx.h"
#include "Bt.h"
#include "TestTab.h"

#ifdef _DEBUG
#define new DEBUG_NEW
#undef THIS_FILE
static char THIS_FILE[] = __FILE__;
#endif

/////////////////////////////////////////////////////////////////////////////
// CTestTab

CTestTab::CTestTab()
{
	m_nWidth = 100;
	m_nCurSel = 0;
	m_nTrack = -1;
	m_pList = NULL;
}

CTestTab::~CTestTab()
{
}


BEGIN_MESSAGE_MAP(CTestTab, CWnd)
	//{{AFX_MSG_MAP(CTestTab)
	ON_WM_ERASEBKGND()
	ON_WM_LBUTTONDOWN()
	ON_WM_LBUTTONUP()
	ON_WM_MOUSEMOVE()
	ON_WM_PAINT()
	//}}AFX_MSG_MAP
END_MESSAGE_MAP()


/////////////////////////////////////////////////////////////////////////////
// CTestTab message handlers

BOOL CTestTab::OnEraseBkgnd(CDC* pDC) 
{
	return TRUE;
}

void CTestTab::OnLButtonDown(UINT nFlags, CPoint point) 
{
	int i = 0,nSize = m_arr.GetSize();
	CRect rect;
	GetClientRect(rect);
	rect.right = m_nWidth+1;

	while(i<nSize)
	{
		if(rect.PtInRect(point))
		{
			if(i != m_nCurSel)
			{
				m_nCurSel = i;
				NMHDR hdr = {GetSafeHwnd(),GetDlgCtrlID(),TCN_SELCHANGE};
				GetParent() ->SendMessage(WM_NOTIFY,(WPARAM)GetDlgCtrlID(),(LPARAM)&hdr);
				Invalidate(FALSE);
			}
			break;
		}
		rect.OffsetRect(m_nWidth,0);
		++i;
	}
	CWnd::OnLButtonDown(nFlags, point);
}

void CTestTab::OnLButtonUp(UINT nFlags, CPoint point) 
{
	// TODO: Add your message handler code here and/or call default
	
	CWnd::OnLButtonUp(nFlags, point);
}

void CTestTab::OnMouseMove(UINT nFlags, CPoint point) 
{
	int i = 0,nSize = m_arr.GetSize();
	CRect rect;
	GetClientRect(rect);
	rect.right = m_nWidth * nSize;
	if(rect.PtInRect(point))
	{
		if(GetCapture() != this)
			SetCapture();
	}
	else
	{
		ReleaseCapture();
		m_nTrack = -1;
		Invalidate(FALSE);
	}
	rect.right = m_nWidth;
	while(i<nSize)
	{
		if(rect.PtInRect(point))
		{
			if(m_nTrack != i)
			{
				m_nTrack = i;
				Invalidate(FALSE);
				break;
			}
		}
		rect.OffsetRect(m_nWidth,0);
		++i;
	}
	CWnd::OnMouseMove(nFlags, point);
}
#ifndef COLOR_HOTLIGHT
#define COLOR_HOTLIGHT                  26
#endif
#ifndef COLOR_GRADIENTINACTIVECAPTION   
#define COLOR_GRADIENTINACTIVECAPTION   28
#endif

void CTestTab::OnPaint() 
{
	CPaintDC dc(this); // device context for painting
	CRect rect,rc;
	GetClientRect(rect);
	rc = rect;
	dc.SetBkMode(TRANSPARENT);
	//dc.Rectangle(rect);
	int i = 0,nSize = m_arr.GetSize();
	rc.right = m_nWidth+1;
	static CBrush br(GetSysColor(COLOR_MENU)),bs(GetSysColor(COLOR_WINDOW)),
		bt(GetSysColor(COLOR_GRADIENTINACTIVECAPTION));
	while(i<nSize)
	{
	
		if(i==m_nCurSel)
		{
			dc.SetTextColor(GetSysColor(COLOR_WINDOWTEXT));
			dc.SelectObject(bs);
		}
		else
		{
			if(i == m_nTrack)
			{
				dc.SetTextColor(GetSysColor(COLOR_HOTLIGHT));
				dc.SelectObject(bt);
			
			}
			else
			{
				dc.SetTextColor(GetSysColor(COLOR_WINDOWTEXT));
				dc.SelectObject(br);
			}
		}
		dc.Rectangle(rc);
		rect = rc;
		rect.left +=4;
		m_pList ->Draw(&dc,m_arr[i].nImage,rect.TopLeft(),ILD_TRANSPARENT);
		rect.left += 20;
		dc.DrawText(m_arr[i].szText,rect,DT_CENTER|DT_VCENTER|DT_SINGLELINE);
		rc.OffsetRect(m_nWidth,0);
		++i;
	}
	
	// Do not call CWnd::OnPaint() for painting messages
}

BOOL CTestTab::Create(DWORD dwStyle, const RECT &rect, CWnd *pParentWnd, UINT nID)
{
	return CWnd::Create(NULL,NULL,WS_CHILD|dwStyle,rect,pParentWnd,nID);
}

int CTestTab::SetCurSel( int nItem )
{
	int nSel = m_nCurSel;
	m_nCurSel = nItem;
	if(nSel != nItem)
		Invalidate(FALSE);
	return nSel;
}

BOOL CTestTab::InsertItem( int nItem, LPCTSTR lpszItem )
{
	SData data ;
	data.szText  = lpszItem;
	data.nImage = 0;
	m_arr.InsertAt(nItem,data);
	Invalidate(FALSE);
	return TRUE;
}

CImageList *CTestTab::SetImageList(CImageList *pImageList)
{
	CImageList *p = m_pList;
	m_pList = pImageList;
	return p;
}

BOOL CTestTab::InsertItem(int nItem, LPCTSTR lpszItem, int nImage)
{
	SData data ;
	data.szText  = lpszItem;
	data.nImage = nImage;
	m_arr.InsertAt(nItem,data);
	Invalidate(FALSE);
	return TRUE;
}

// BtDlg.cpp : implementation file
//

#include "stdafx.h"
#include "Bt.h"
#include "BtDlg.h"

#ifdef _DEBUG
#define new DEBUG_NEW
#undef THIS_FILE
static char THIS_FILE[] = __FILE__;
#endif

/////////////////////////////////////////////////////////////////////////////
// CBtDlg dialog

CBtDlg::CBtDlg(CWnd* pParent /*=NULL*/)
	: CDialog(CBtDlg::IDD, pParent)
{
	//{{AFX_DATA_INIT(CBtDlg)
		// NOTE: the ClassWizard will add member initialization here
	//}}AFX_DATA_INIT
	// Note that LoadIcon does not require a subsequent DestroyIcon in Win32
	m_hIcon = AfxGetApp()->LoadIcon(IDR_MAINFRAME);
}

void CBtDlg::DoDataExchange(CDataExchange* pDX)
{
	CDialog::DoDataExchange(pDX);
	//{{AFX_DATA_MAP(CBtDlg)
	DDX_Control(pDX, IDC_SLIDER, m_slider);
	//}}AFX_DATA_MAP
}

BEGIN_MESSAGE_MAP(CBtDlg, CDialog)
	ON_BN_CLICKED(IDC_TEST1,OnTest1)
	ON_BN_CLICKED(IDC_TEST2,OnTest2)
	ON_NOTIFY(TCN_SELCHANGE, 8982, OnSelchangeTab)
	ON_NOTIFY_EX( TTN_NEEDTEXT, 0, OnSetTip )
	//{{AFX_MSG_MAP(CBtDlg)
	ON_WM_PAINT()
	ON_WM_QUERYDRAGICON()
	ON_BN_CLICKED(IDC_BUTTON3, OnButton3)
	ON_NOTIFY(NM_RELEASEDCAPTURE, IDC_SLIDER, OnReleasedcaptureSlider)
	//}}AFX_MSG_MAP
END_MESSAGE_MAP()

/////////////////////////////////////////////////////////////////////////////
// CBtDlg message handlers
extern CBtApp theApp;

BOOL CBtDlg::OnInitDialog()
{
	CDialog::OnInitDialog();
	m_test1.Create("测试1",WS_VISIBLE|WS_CHILD|WS_TABSTOP,CRect(11,11,120,36),this,IDC_TEST1);
	m_test2.CreateEx(WS_EX_CLIENTEDGE|WS_EX_DLGMODALFRAME, "TEST_BTN","测试2",
		WS_VISIBLE|WS_CHILD|WS_TABSTOP,CRect(136,11,236,46),this,IDC_TEST2);
	CFont *pFont = GetFont();
	m_test1.SetFont(pFont);
	m_test2.SetFont(pFont);
	m_iList.Create(32,32,ILC_COLOR32|ILC_MASK,8,8);
	m_iList.Add(theApp.LoadIcon(IDI_UK));
	m_iList.Add(theApp.LoadIcon(IDI_USA));
	m_iList.Add(theApp.LoadIcon(IDI_CAN));
	m_iList.Add(theApp.LoadIcon(IDI_JAPAN));
	m_iList.Add(theApp.LoadIcon(IDI_KOR));
	m_tab.Create(WS_VISIBLE,CRect(11,50,450,80),this,IDC_TAB);
	m_tab.SetImageList(&m_iList);
	m_tab.InsertItem(0,"新闻",2);
	m_tab.InsertItem(1,"财经",3);
	m_tab.InsertItem(2,"娱乐",4);
	m_tab.InsertItem(3,"其他",1);
	m_slider.SetRange(0,2130);
	m_tip.Create(this);
	EnableToolTips(TRUE);
	m_tip.AddTool(&m_test1,"第一测试按钮");
	m_tip.AddTool(&m_test2,"第二测试按钮");
	m_tip.AddTool(GetDlgItem(IDC_BUTTON3),"自定义测试");
	m_tip.AddTool(&m_tab);
	m_tip.AddTool(&m_slider);
	// Set the icon for this dialog.  The framework does this automatically
	//  when the application's main window is not a dialog
	SetIcon(m_hIcon, TRUE);			// Set big icon
	SetIcon(m_hIcon, FALSE);		// Set small icon
	
	// TODO: Add extra initialization here
	
	return TRUE;  // return TRUE  unless you set the focus to a control
}

// If you add a minimize button to your dialog, you will need the code below
//  to draw the icon.  For MFC applications using the document/view model,
//  this is automatically done for you by the framework.

void CBtDlg::OnPaint() 
{
	if (IsIconic())
	{
		CPaintDC dc(this); // device context for painting

		SendMessage(WM_ICONERASEBKGND, (WPARAM) dc.GetSafeHdc(), 0);

		// Center icon in client rectangle
		int cxIcon = GetSystemMetrics(SM_CXICON);
		int cyIcon = GetSystemMetrics(SM_CYICON);
		CRect rect;
		GetClientRect(&rect);
		int x = (rect.Width() - cxIcon + 1) / 2;
		int y = (rect.Height() - cyIcon + 1) / 2;

		// Draw the icon
		dc.DrawIcon(x, y, m_hIcon);
	}
	else
	{
		CDialog::OnPaint();
	}
}

// The system calls this to obtain the cursor to display while the user drags
//  the minimized window.
HCURSOR CBtDlg::OnQueryDragIcon()
{
	return (HCURSOR) m_hIcon;
}

void CBtDlg::OnOK() 
{
	// TODO: Add extra validation here
	
	CDialog::OnOK();
}

void CBtDlg::OnButton3() 
{
	// TODO: Add your control notification handler code here
	
}

void CBtDlg::OnTest1()
{
	AfxMessageBox("点击了Test1按钮");

}

void CBtDlg::OnTest2()
{
	AfxMessageBox("点击了Test2按钮");
}

void CBtDlg::OnSelchangeTab(NMHDR* pNMHDR, LRESULT* pResult)
{
	int nSel = m_tab.GetCurSel();

	CString str;
	str.Format("当前选中第%d分页:",nSel);
	str += m_tab.GetItemText(nSel);
	SetWindowText(str);
	*pResult = 0;
}

void CBtDlg::OnReleasedcaptureSlider(NMHDR* pNMHDR, LRESULT* pResult) 
{
	int nPos = m_slider.GetPos();
	CString str;
	str.Format("当前位置：%d",nPos);
	SetWindowText(str);
	*pResult = 0;
}

BOOL CBtDlg::PreTranslateMessage(MSG* pMsg) 
{
	m_tip.RelayEvent(pMsg);
	return CDialog::PreTranslateMessage(pMsg);
}

BOOL CBtDlg::OnSetTip(UINT id, NMHDR *pNMHDR, LRESULT *pResult)
{
	TOOLTIPTEXT *pTTT = (TOOLTIPTEXT *)pNMHDR;
    UINT nID =pNMHDR->idFrom;
    if (pTTT->uFlags & TTF_IDISHWND)
    {
		if(pTTT ->uFlags==3)
			return TRUE;

        nID = ::GetDlgCtrlID((HWND)nID);
		pTTT->hinst = AfxGetResourceHandle();
        switch(nID)
        {
		case IDC_TAB:
			{
			CString str;
			int nSel = m_tab.GetCurSel();
			str.Format("当前在第 %d 分页：",nSel);
			str += m_tab.GetItemText(nSel);
            strcpy(pTTT->lpszText ,str);
            

            return TRUE;
			}
		case IDC_SLIDER:
			{
				CString str;
				str.Format("当前播放位置：%d",m_slider.GetPos());
				strcpy(pTTT->lpszText,str);
				return TRUE;
			}
        }
    }

	return FALSE;
}

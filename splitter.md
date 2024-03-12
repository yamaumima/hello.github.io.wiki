```cpp
#if !defined(AFX_SPLITEX_H__F3EEF0DD_13D2_4947_94D6_FA7608B94D10__INCLUDED_)
#define AFX_SPLITEX_H__F3EEF0DD_13D2_4947_94D6_FA7608B94D10__INCLUDED_

#if _MSC_VER > 1000
#pragma once
#endif // _MSC_VER > 1000
// SplitEx.h : header file
//

/////////////////////////////////////////////////////////////////////////////
// CSplitEx window

class CSplitEx : public CSplitterWnd
{
// Construction
public:
	CSplitEx();

// Attributes
public:

// Operations
public:

// Overrides
	// ClassWizard generated virtual function overrides
	//{{AFX_VIRTUAL(CSplitEx)
	//}}AFX_VIRTUAL

// Implementation
public:
	virtual ~CSplitEx();

	// Generated message map functions
protected:
	//{{AFX_MSG(CSplitEx)
	afx_msg BOOL OnEraseBkgnd(CDC* pDC);
	afx_msg void OnPaint();
	//}}AFX_MSG
	DECLARE_MESSAGE_MAP()
};

/////////////////////////////////////////////////////////////////////////////

//{{AFX_INSERT_LOCATION}}
// Microsoft Visual C++ will insert additional declarations immediately before the previous line.

#endif // !defined(AFX_SPLITEX_H__F3EEF0DD_13D2_4947_94D6_FA7608B94D10__INCLUDED_)

// LeftView.cpp : implementation file
//

#include "stdafx.h"
#include "Sp.h"
#include "LeftView.h"
#include "MainFrm.h"
#ifdef _DEBUG
#define new DEBUG_NEW
#undef THIS_FILE
static char THIS_FILE[] = __FILE__;
#endif

/////////////////////////////////////////////////////////////////////////////
// CLeftView

IMPLEMENT_DYNCREATE(CLeftView, CTreeView)

CLeftView::CLeftView():m_tree(GetTreeCtrl())
{
}

CLeftView::~CLeftView()
{
}


BEGIN_MESSAGE_MAP(CLeftView, CTreeView)
	//{{AFX_MSG_MAP(CLeftView)
	ON_NOTIFY_REFLECT(TVN_SELCHANGED, OnSelchanged)
	//}}AFX_MSG_MAP
END_MESSAGE_MAP()

/////////////////////////////////////////////////////////////////////////////
// CLeftView drawing

void CLeftView::OnDraw(CDC* pDC)
{
	CDocument* pDoc = GetDocument();
	// TODO: add draw code here
}

/////////////////////////////////////////////////////////////////////////////
// CLeftView diagnostics

#ifdef _DEBUG
void CLeftView::AssertValid() const
{
	CTreeView::AssertValid();
}

void CLeftView::Dump(CDumpContext& dc) const
{
	CTreeView::Dump(dc);
}
#endif //_DEBUG

/////////////////////////////////////////////////////////////////////////////
// CLeftView message handlers

void CLeftView::OnInitialUpdate() 
{
	CTreeView::OnInitialUpdate();
	static int i = 0;
	if(i++)
		return;

	m_tree.ModifyStyle(0,TVS_HASLINES|TVS_HASBUTTONS|TVS_SHOWSELALWAYS|
		TVS_EDITLABELS|TVS_SHOWSELALWAYS |TVS_LINESATROOT);
	HTREEITEM hItem = m_tree.InsertItem("我的电脑");
	char s[256];
	 GetLogicalDriveStrings(sizeof(s),s);
	char * p = s;
	CString str;
	while(*p)
	{
		str = p;
		int nLen = str.GetLength();
		if(nLen<1)
			break;
		if(str[nLen-1]=='\\')
			str = str.Left(nLen-1);
		m_tree.InsertItem(str,hItem);
		p += nLen+1;
	}
	
	m_tree.Expand(hItem,TVE_EXPAND);
	
}

void CLeftView::OnSelchanged(NMHDR* pNMHDR, LRESULT* pResult) 
{
	NM_TREEVIEW* p = (NM_TREEVIEW*)pNMHDR;
	HTREEITEM hItem = p ->itemNew.hItem;
	CString szText = m_tree.GetItemText(hItem);
	CMainFrame* pFrame = (CMainFrame*)AfxGetMainWnd() ;
	pFrame ->SetWindowText(szText);
	if(m_tree.GetRootItem()!=hItem)
		pFrame ->m_pRightView ->Refresh(szText);
	//else ...
	*pResult = 0;
}
// MainFrm.cpp : implementation of the CMainFrame class
//

#include "stdafx.h"
#include "Sp.h"
#include "LeftView.h"
#include "RightView.h"
#include "MainFrm.h"

#ifdef _DEBUG
#define new DEBUG_NEW
#undef THIS_FILE
static char THIS_FILE[] = __FILE__;
#endif

/////////////////////////////////////////////////////////////////////////////
// CMainFrame

IMPLEMENT_DYNAMIC(CMainFrame, CFrameWnd)

BEGIN_MESSAGE_MAP(CMainFrame, CFrameWnd)
	//{{AFX_MSG_MAP(CMainFrame)
		// NOTE - the ClassWizard will add and remove mapping macros here.
		//    DO NOT EDIT what you see in these blocks of generated code !
	ON_WM_CREATE()
	ON_WM_SETFOCUS()
	//}}AFX_MSG_MAP
END_MESSAGE_MAP()

static UINT indicators[] =
{
	ID_SEPARATOR,           // status line indicator
	ID_INDICATOR_CAPS,
	ID_INDICATOR_NUM,
	ID_INDICATOR_SCRL,
};

/////////////////////////////////////////////////////////////////////////////
// CMainFrame construction/destruction

CMainFrame::CMainFrame()
{
	m_pLeftView = NULL;
	m_pRightView = NULL;
}

CMainFrame::~CMainFrame()
{
}

int CMainFrame::OnCreate(LPCREATESTRUCT lpCreateStruct)
{
	if (CFrameWnd::OnCreate(lpCreateStruct) == -1)
		return -1;

	
	if (!m_wndToolBar.CreateEx(this, TBSTYLE_FLAT, WS_CHILD | WS_VISIBLE | CBRS_TOP
		| CBRS_GRIPPER | CBRS_TOOLTIPS | CBRS_FLYBY | CBRS_SIZE_DYNAMIC) ||
		!m_wndToolBar.LoadToolBar(IDR_MAINFRAME))
	{
		TRACE0("Failed to create toolbar\n");
		return -1;      // fail to create
	}

	if (!m_wndStatusBar.Create(this) ||
		!m_wndStatusBar.SetIndicators(indicators,
		  sizeof(indicators)/sizeof(UINT)))
	{
		TRACE0("Failed to create status bar\n");
		return -1;      // fail to create
	}

	// TODO: Delete these three lines if you don't want the toolbar to
	//  be dockable
	m_wndToolBar.EnableDocking(CBRS_ALIGN_ANY);
	EnableDocking(CBRS_ALIGN_ANY);
	DockControlBar(&m_wndToolBar);

	return 0;
}

BOOL CMainFrame::PreCreateWindow(CREATESTRUCT& cs)
{
	if( !CFrameWnd::PreCreateWindow(cs) )
		return FALSE;
	// TODO: Modify the Window class or styles here by modifying
	//  the CREATESTRUCT cs

	return TRUE;
}

/////////////////////////////////////////////////////////////////////////////
// CMainFrame diagnostics

#ifdef _DEBUG
void CMainFrame::AssertValid() const
{
	CFrameWnd::AssertValid();
}

void CMainFrame::Dump(CDumpContext& dc) const
{
	CFrameWnd::Dump(dc);
}

#endif //_DEBUG

/////////////////////////////////////////////////////////////////////////////
// CMainFrame message handlers
void CMainFrame::OnSetFocus(CWnd* pOldWnd)
{
	// forward focus to the view window
	m_pLeftView ->SetFocus();
}

BOOL CMainFrame::OnCmdMsg(UINT nID, int nCode, void* pExtra, AFX_CMDHANDLERINFO* pHandlerInfo)
{//接收到了菜单和工具栏按钮消息，分发到所有子窗口内
	// let the view have first crack at the command
//	if (m_wndView.OnCmdMsg(nID, nCode, pExtra, pHandlerInfo))
//		return TRUE;
	// otherwise, do default handling
	if(m_pLeftView && m_pLeftView ->OnCmdMsg(nID, nCode, pExtra, pHandlerInfo))
		return TRUE;
	if(m_pRightView && m_pRightView->OnCmdMsg(nID, nCode, pExtra, pHandlerInfo))
		return TRUE;
	return CFrameWnd::OnCmdMsg(nID, nCode, pExtra, pHandlerInfo);
}

BOOL CMainFrame::OnCreateClient(LPCREATESTRUCT lpcs, CCreateContext* pContext) 
{
	m_split.CreateStatic(this,1,2);
	m_split.CreateView(0,0,RUNTIME_CLASS(CLeftView),CSize(180,0),NULL);
	m_split.CreateView(0,1,RUNTIME_CLASS(CRightView),CSize(0,0),NULL);

	m_pLeftView = (CLeftView*)m_split.GetPane(0,0);
	m_pRightView = (CRightView*)m_split.GetPane(0,1);

	return TRUE;
}
// RightView.cpp : implementation file
//

#include "stdafx.h"
#include "Sp.h"
#include "RightView.h"

#ifdef _DEBUG
#define new DEBUG_NEW
#undef THIS_FILE
static char THIS_FILE[] = __FILE__;
#endif

/////////////////////////////////////////////////////////////////////////////
// CRightView

IMPLEMENT_DYNCREATE(CRightView, CListView)

CRightView::CRightView():m_list(GetListCtrl())
{
}

CRightView::~CRightView()
{
}


BEGIN_MESSAGE_MAP(CRightView, CListView)
	//{{AFX_MSG_MAP(CRightView)
	ON_COMMAND(ID_EDIT_SELECT_ALL, OnEditSelectAll)
	//}}AFX_MSG_MAP
END_MESSAGE_MAP()

/////////////////////////////////////////////////////////////////////////////
// CRightView drawing

void CRightView::OnDraw(CDC* pDC)
{
	CDocument* pDoc = GetDocument();
	// TODO: add draw code here
}

/////////////////////////////////////////////////////////////////////////////
// CRightView diagnostics

#ifdef _DEBUG
void CRightView::AssertValid() const
{
	CListView::AssertValid();
}

void CRightView::Dump(CDumpContext& dc) const
{
	CListView::Dump(dc);
}
#endif //_DEBUG

/////////////////////////////////////////////////////////////////////////////
// CRightView message handlers

void CRightView::OnInitialUpdate() 
{
	CListView::OnInitialUpdate();
	static int i=0;
	if(i++)return;
	m_list.ModifyStyle(0,LVS_REPORT|LVS_SHOWSELALWAYS);
	m_list.InsertColumn(0,"名称",0,220);
	m_list.InsertColumn(1,"大小",0,120);
	m_list.InsertColumn(2,"类型",0,120);
	m_list.InsertColumn(3,"修改时间",0,120);
	
}

void CRightView::Refresh(CString szPath)
{
	m_list.DeleteAllItems();
	if(szPath.IsEmpty())
		return;
	CFileFind ff;
	BOOL b = ff.FindFile(szPath+"\\*.*");
	int i = 0;
	CString str;
	while(b)
	{
		b = ff.FindNextFile();
		if(ff.IsHidden())
			continue;
		m_list.InsertItem(i,ff.GetFileName());
		if(ff.IsDirectory())
		{
			m_list.SetItemText(i,2,"文件夹");
		}
		else
		{
			int nLen = ff.GetLength();
			str.Format("%d",nLen);
			m_list.SetItemText(i,1,str);
			m_list.SetItemText(i,2,"文件");
		}
		FILETIME ft;
		ff.GetLastWriteTime(&ft);
		COleDateTime time(ft);
		m_list.SetItemText(i,3,time.Format("%Y-%m-%d %H:%M"));
		//....
	}
}

void CRightView::OnEditSelectAll() 
{
	int i = 0,nSize = m_list.GetItemCount();
	while(i<nSize)
	{
		m_list.SetItemState(i,LVIS_SELECTED,LVIS_SELECTED);
		++i;
	}
	SetFocus();

}

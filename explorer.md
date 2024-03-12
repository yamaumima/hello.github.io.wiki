```cpp
// AddrBar.cpp : implementation file
//

#include "stdafx.h"
#include "Brow.h"
#include "AddrBar.h"

#ifdef _DEBUG
#define new DEBUG_NEW
#undef THIS_FILE
static char THIS_FILE[] = __FILE__;
#endif

/////////////////////////////////////////////////////////////////////////////
// CAddrBar dialog


CAddrBar::CAddrBar(CWnd* pParent /*=NULL*/)
{
	//{{AFX_DATA_INIT(CAddrBar)
	//}}AFX_DATA_INIT
}


void CAddrBar::DoDataExchange(CDataExchange* pDX)
{
	CDialogBar::DoDataExchange(pDX);
	//{{AFX_DATA_MAP(CAddrBar)
	//}}AFX_DATA_MAP
}


BEGIN_MESSAGE_MAP(CAddrBar, CDialogBar)
	//{{AFX_MSG_MAP(CAddrBar)
	ON_CBN_SELCHANGE(IDC_ADDR, OnSelchangeAddr)
	//}}AFX_MSG_MAP
END_MESSAGE_MAP()

/////////////////////////////////////////////////////////////////////////////
// CAddrBar message handlers

BOOL CAddrBar::OnInitDialog() 
{
	m_addr.SubclassDlgItem(IDC_ADDR,this);
	//m_addr.AddString("www.baojy.com");
	HKEY hKey = NULL;
	LPCSTR sa = "Software\\Microsoft\\Internet Explorer\\TypedURLs";
	LONG nRes = RegOpenKeyEx(HKEY_CURRENT_USER,sa,0,KEY_ALL_ACCESS,&hKey);
	if(nRes)
		return FALSE;
	CString szURL;
	int i = 0;
	BYTE buf[2048] = {0};
	while(i<100)
	{
		szURL.Format("url%d",i+1);
		DWORD dwSize = sizeof(buf);
		if(ERROR_SUCCESS!=RegQueryValueEx(hKey,szURL,0,NULL,buf,&dwSize))
			break;
		m_addr.AddString((LPCSTR)buf);
		++i;
	}
	


	//HKEY_CURRENT_USER\Software\Microsoft\Internet Explorer\TypedURLs	
	return TRUE;  // return TRUE unless you set the focus to a control
	              // EXCEPTION: OCX Property Pages should return FALSE
}

void CAddrBar::OnSelchangeAddr() 
{
	GetParent() ->PostMessage(WM_COMMAND,IDC_GO);
}

#include "stdafx.h"
#include "Brow.h"

#include "MainFrm.h"
#include "ChildFrm.h"

#ifdef _DEBUG
#define new DEBUG_NEW
#undef THIS_FILE
static char THIS_FILE[] = __FILE__;
#endif

/////////////////////////////////////////////////////////////////////////////
// CBrowApp

BEGIN_MESSAGE_MAP(CBrowApp, CWinApp)
	//{{AFX_MSG_MAP(CBrowApp)
	ON_COMMAND(ID_APP_ABOUT, OnAppAbout)
		// NOTE - the ClassWizard will add and remove mapping macros here.
		//    DO NOT EDIT what you see in these blocks of generated code!
	ON_COMMAND(ID_FILE_NEW, OnFileNew)
	//}}AFX_MSG_MAP
END_MESSAGE_MAP()

/////////////////////////////////////////////////////////////////////////////
// CBrowApp construction

CBrowApp::CBrowApp()
{
	// TODO: add construction code here,
	// Place all significant initialization in InitInstance
}

/////////////////////////////////////////////////////////////////////////////
// The one and only CBrowApp object

CBrowApp theApp;

/////////////////////////////////////////////////////////////////////////////
// CBrowApp initialization

BOOL CBrowApp::InitInstance()
{
	CMDIFrameWnd* pFrame = new CMainFrame;
	m_pMainWnd = pFrame;

	// create main MDI frame window
	if (!pFrame->LoadFrame(IDR_MAINFRAME))
		return FALSE;

	// try to load shared MDI menus and accelerator table
	//TODO: add additional member variables and load calls for
	//	additional menu types your application may need. 

	HINSTANCE hInst = AfxGetResourceHandle();
	m_hMDIMenu  = ::LoadMenu(hInst, MAKEINTRESOURCE(IDR_BROWTYPE));
	m_hMDIAccel = ::LoadAccelerators(hInst, MAKEINTRESOURCE(IDR_BROWTYPE));



	// The main window has been initialized, so show and update it.
	pFrame->ShowWindow(m_nCmdShow);
	pFrame->UpdateWindow();

	return TRUE;
}

/////////////////////////////////////////////////////////////////////////////
// CBrowApp message handlers

int CBrowApp::ExitInstance() 
{
	//TODO: handle additional resources you may have added
	if (m_hMDIMenu != NULL)
		FreeResource(m_hMDIMenu);
	if (m_hMDIAccel != NULL)
		FreeResource(m_hMDIAccel);

	return CWinApp::ExitInstance();
}

void CBrowApp::OnFileNew() 
{
	CMainFrame* pFrame = STATIC_DOWNCAST(CMainFrame, m_pMainWnd);

	// create a new MDI child window
	pFrame->CreateNewChild(
		RUNTIME_CLASS(CChildFrame), IDR_BROWTYPE, m_hMDIMenu, m_hMDIAccel);
}
// CBrowView

IMPLEMENT_DYNCREATE(CBrowView, CHtmlView)

CBrowView::CBrowView()
{
	//{{AFX_DATA_INIT(CBrowView)
		// NOTE: the ClassWizard will add member initialization here
	//}}AFX_DATA_INIT
}

CBrowView::~CBrowView()
{
}

void CBrowView::DoDataExchange(CDataExchange* pDX)
{
	CHtmlView::DoDataExchange(pDX);
	//{{AFX_DATA_MAP(CBrowView)
		// NOTE: the ClassWizard will add DDX and DDV calls here
	//}}AFX_DATA_MAP
}


BEGIN_MESSAGE_MAP(CBrowView, CHtmlView)
	//{{AFX_MSG_MAP(CBrowView)
		// NOTE - the ClassWizard will add and remove mapping macros here.
	//}}AFX_MSG_MAP
END_MESSAGE_MAP()

/////////////////////////////////////////////////////////////////////////////
// CBrowView diagnostics

#ifdef _DEBUG
void CBrowView::AssertValid() const
{
	CHtmlView::AssertValid();
}

void CBrowView::Dump(CDumpContext& dc) const
{
	CHtmlView::Dump(dc);
}
#endif //_DEBUG

/////////////////////////////////////////////////////////////////////////////
// CBrowView message handlers

void CBrowView::OnInitialUpdate() 
{
	Navigate2(_T("about:blank"),NULL,NULL);
}

//

#include "stdafx.h"
#include "Brow.h"
#include "ChildFrm.h"
#include "MainFrm.h"

#ifdef _DEBUG
#define new DEBUG_NEW
#undef THIS_FILE
static char THIS_FILE[] = __FILE__;
#endif

/////////////////////////////////////////////////////////////////////////////
// CMainFrame

IMPLEMENT_DYNAMIC(CMainFrame, CMDIFrameWnd)

BEGIN_MESSAGE_MAP(CMainFrame, CMDIFrameWnd)
	//{{AFX_MSG_MAP(CMainFrame)
	ON_WM_CREATE()
	ON_BN_CLICKED(IDC_GO, OnGo)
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
	// TODO: add member initialization code here
	
}

CMainFrame::~CMainFrame()
{
}

int CMainFrame::OnCreate(LPCREATESTRUCT lpCreateStruct)
{
	if (CMDIFrameWnd::OnCreate(lpCreateStruct) == -1)
		return -1;
	
	if (!m_wndToolBar.CreateEx(this, TBSTYLE_FLAT, WS_CHILD | WS_VISIBLE | CBRS_TOP
		| CBRS_GRIPPER | CBRS_TOOLTIPS | CBRS_FLYBY | CBRS_SIZE_DYNAMIC) ||
		!m_wndToolBar.LoadToolBar(IDR_MAINFRAME))
	{
		TRACE0("Failed to create toolbar\n");
		return -1;      // fail to create
	}
	m_addrBar.Create(this,IDD_ADDR_BAR,CBRS_TOP,IDD_ADDR_BAR);
	m_addrBar.OnInitDialog();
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
	if( !CMDIFrameWnd::PreCreateWindow(cs) )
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
	CMDIFrameWnd::AssertValid();
}

void CMainFrame::Dump(CDumpContext& dc) const
{
	CMDIFrameWnd::Dump(dc);
}

#endif //_DEBUG

/////////////////////////////////////////////////////////////////////////////
// CMainFrame message handlers

extern CBrowApp theApp;
void CMainFrame::OnGo() 
{//凡是当DialogBar接到的消息都会自动送给它的父窗口
	

	// create a new MDI child window
	CChildFrame* pFrame = (CChildFrame*)CreateNewChild(	RUNTIME_CLASS(CChildFrame), IDR_BROWTYPE, 
		theApp.m_hMDIMenu, NULL);
	CString str;
	m_addrBar.GetDlgItemText(IDC_ADDR,str);
	pFrame ->m_pView ->Navigate2(str);

}
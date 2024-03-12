```cpp
// Page1.cpp : implementation file
//

#include "stdafx.h"
#include "Us.h"
#include "Page1.h"

#ifdef _DEBUG
#define new DEBUG_NEW
#undef THIS_FILE
static char THIS_FILE[] = __FILE__;
#endif

/////////////////////////////////////////////////////////////////////////////
// CPage1 dialog

// UsDlg.cpp : implementation file
//

#include "stdafx.h"
#include "Us.h"
#include "UsDlg.h"

#ifdef _DEBUG
#define new DEBUG_NEW
#undef THIS_FILE
static char THIS_FILE[] = __FILE__;
#endif

/////////////////////////////////////////////////////////////////////////////
// CUsDlg dialog

CUsDlg::CUsDlg(CWnd* pParent /*=NULL*/)
	: CDialog(CUsDlg::IDD, pParent)
{
	//{{AFX_DATA_INIT(CUsDlg)
		// NOTE: the ClassWizard will add member initialization here
	//}}AFX_DATA_INIT
	// Note that LoadIcon does not require a subsequent DestroyIcon in Win32
	m_hIcon = AfxGetApp()->LoadIcon(IDR_MAINFRAME);
	m_nSel = 0;
}

void CUsDlg::DoDataExchange(CDataExchange* pDX)
{
	CDialog::DoDataExchange(pDX);
	//{{AFX_DATA_MAP(CUsDlg)
		// NOTE: the ClassWizard will add DDX and DDV calls here
	//}}AFX_DATA_MAP
}

BEGIN_MESSAGE_MAP(CUsDlg, CDialog)
	//{{AFX_MSG_MAP(CUsDlg)
	ON_WM_PAINT()
	ON_WM_QUERYDRAGICON()
	ON_BN_CLICKED(IDC_FINISH, OnFinish)
	ON_BN_CLICKED(IDC_BACK, OnBack)
	//}}AFX_MSG_MAP
END_MESSAGE_MAP()

/////////////////////////////////////////////////////////////////////////////
// CUsDlg message handlers

BOOL CUsDlg::OnInitDialog()
{
	CDialog::OnInitDialog();

	m_p1.Create(IDD_PAGE1,this);
	m_p2.Create(IDD_PAGE2,this);
	m_p3.Create(IDD_PAGE3,this);
	CRect rect,rt;
	GetClientRect(rect);

	GetDlgItem(IDOK)->GetWindowRect(rt);//屏幕坐标系
	ScreenToClient(rt);
	rect.bottom = rt.top;
	m_p1.MoveWindow(rect);
	m_p2.MoveWindow(rect);
	m_p3.MoveWindow(rect);
	
	SetIcon(m_hIcon, TRUE);			// Set big icon
	SetIcon(m_hIcon, FALSE);		// Set small icon
	
	// TODO: Add extra initialization here
	
	return TRUE;  // return TRUE  unless you set the focus to a control
}

// If you add a minimize button to your dialog, you will need the code below
//  to draw the icon.  For MFC applications using the document/view model,
//  this is automatically done for you by the framework.

void CUsDlg::OnPaint() 
{
	CPaintDC dc(this); // device context for painting
	CWnd* ps[] = {&m_p1,&m_p2,&m_p3};
	ps[m_nSel] ->SetFocus();

}

// The system calls this to obtain the cursor to display while the user drags
//  the minimized window.
HCURSOR CUsDlg::OnQueryDragIcon()
{
	return (HCURSOR) m_hIcon;
}

void CUsDlg::OnFinish() 
{
	m_p1.UpdateData();
	m_p2.UpdateData();
	m_p3.UpdateData();
	EndDialog(IDC_FINISH);
}

void CUsDlg::OnOK() 
{//下一步
	++m_nSel;
	SelectPage();
}

void CUsDlg::OnBack() 
{
	--m_nSel;
	SelectPage();
}

void CUsDlg::SelectPage()
{
	CWnd* ps[] = {&m_p1,&m_p2,&m_p3};
	int i = 0;
	while(i<sizeof(ps)/sizeof(ps[0]))
		ps[i++] ->ShowWindow(i== m_nSel?SW_SHOW:SW_HIDE);
	GetDlgItem(IDOK) ->EnableWindow(m_nSel != 2);
	GetDlgItem(IDC_BACK) ->EnableWindow(m_nSel);
}

CPage1::CPage1(CWnd* pParent /*=NULL*/)
	: CDialog(CPage1::IDD, pParent)
{
	//{{AFX_DATA_INIT(CPage1)
	m_szName = _T("");
	m_szNumb = _T("");
	m_nSex = 0;
	//}}AFX_DATA_INIT
}


void CPage1::DoDataExchange(CDataExchange* pDX)
{
	CDialog::DoDataExchange(pDX);
	//{{AFX_DATA_MAP(CPage1)
	DDX_Text(pDX, IDC_NAME, m_szName);
	DDX_Text(pDX, IDC_NUMB, m_szNumb);
	DDX_Radio(pDX, IDC_SEX, m_nSex);
	//}}AFX_DATA_MAP
}


BEGIN_MESSAGE_MAP(CPage1, CDialog)
	//{{AFX_MSG_MAP(CPage1)
	//}}AFX_MSG_MAP
END_MESSAGE_MAP()

/////////////////////////////////////////////////////////////////////////////
// CPage1 message handlers

void CPage1::OnOK() 
{
	GetParent() ->PostMessage(WM_COMMAND,IDOK);
	
	//CDialog::OnOK();
}

void CPage1::OnCancel() 
{
	GetParent() ->PostMessage(WM_COMMAND,IDCANCEL);	
}

// Page2.cpp : implementation file
//

#include "stdafx.h"
#include "Us.h"
#include "Page2.h"

#ifdef _DEBUG
#define new DEBUG_NEW
#undef THIS_FILE
static char THIS_FILE[] = __FILE__;
#endif

/////////////////////////////////////////////////////////////////////////////
// CPage2 dialog


CPage2::CPage2(CWnd* pParent /*=NULL*/)
	: CDialog(CPage2::IDD, pParent)
{
	//{{AFX_DATA_INIT(CPage2)
	m_birth = COleDateTime(1990,1,1,0,0,0);
	m_nBlood = 0;
	m_szHome = _T("");
	//}}AFX_DATA_INIT
}


void CPage2::DoDataExchange(CDataExchange* pDX)
{
	CDialog::DoDataExchange(pDX);
	//{{AFX_DATA_MAP(CPage2)
	DDX_DateTimeCtrl(pDX, IDC_BIRTH, m_birth);
	DDX_CBIndex(pDX, IDC_BLOOD, m_nBlood);
	DDX_Text(pDX, IDC_HOME, m_szHome);
	//}}AFX_DATA_MAP
}


BEGIN_MESSAGE_MAP(CPage2, CDialog)
	//{{AFX_MSG_MAP(CPage2)
	//}}AFX_MSG_MAP
END_MESSAGE_MAP()

/////////////////////////////////////////////////////////////////////////////
// CPage2 message handlers

void CPage2::OnOK() 
{
	GetParent() ->PostMessage(WM_COMMAND,IDOK);	
	//CDialog::OnOK();
}

void CPage2::OnCancel() 
{
	GetParent() ->PostMessage(WM_COMMAND,IDCANCEL);		
//	CDialog::OnCancel();
}

// Page3.cpp : implementation file
//

#include "stdafx.h"
#include "Us.h"
#include "Page3.h"

#ifdef _DEBUG
#define new DEBUG_NEW
#undef THIS_FILE
static char THIS_FILE[] = __FILE__;
#endif

/////////////////////////////////////////////////////////////////////////////
// CPage3 dialog


CPage3::CPage3(CWnd* pParent /*=NULL*/)
	: CDialog(CPage3::IDD, pParent)
{
	//{{AFX_DATA_INIT(CPage3)
	m_szAddr = _T("");
	m_szEmail = _T("");
	m_szTel = _T("");
	//}}AFX_DATA_INIT
}


void CPage3::DoDataExchange(CDataExchange* pDX)
{
	CDialog::DoDataExchange(pDX);
	//{{AFX_DATA_MAP(CPage3)
	DDX_Text(pDX, IDC_ADDR, m_szAddr);
	DDX_Text(pDX, IDC_EMAIL, m_szEmail);
	DDX_Text(pDX, IDC_TEL, m_szTel);
	//}}AFX_DATA_MAP
}


BEGIN_MESSAGE_MAP(CPage3, CDialog)
	//{{AFX_MSG_MAP(CPage3)
	//}}AFX_MSG_MAP
END_MESSAGE_MAP()

/////////////////////////////////////////////////////////////////////////////
// CPage3 message handlers

void CPage3::OnOK() 
{
	GetParent() ->PostMessage(WM_COMMAND,IDC_FINISH);	
//	CDialog::OnOK();
}

void CPage3::OnCancel() 
{
	GetParent() ->PostMessage(WM_COMMAND,IDCANCEL);	
	
//	CDialog::OnCancel();
}
// ModDlg.cpp : implementation file
//

#include "stdafx.h"
#include "Us.h"
#include "ModDlg.h"

#ifdef _DEBUG
#define new DEBUG_NEW
#undef THIS_FILE
static char THIS_FILE[] = __FILE__;
#endif

/////////////////////////////////////////////////////////////////////////////
// CModDlg dialog


CModDlg::CModDlg(CWnd* pParent /*=NULL*/)
	: CDialog(CModDlg::IDD, pParent)
{
	//{{AFX_DATA_INIT(CModDlg)
		// NOTE: the ClassWizard will add member initialization here
	//}}AFX_DATA_INIT
}


void CModDlg::DoDataExchange(CDataExchange* pDX)
{
	CDialog::DoDataExchange(pDX);
	//{{AFX_DATA_MAP(CModDlg)
	DDX_Control(pDX, IDC_TAB, m_tab);
	//}}AFX_DATA_MAP
}

//Notify BN_CLICKED (BUTTON NOTIFY)
BEGIN_MESSAGE_MAP(CModDlg, CDialog)
	//{{AFX_MSG_MAP(CModDlg)
	ON_NOTIFY(TCN_SELCHANGE, IDC_TAB, OnSelchangeTab)
	//}}AFX_MSG_MAP
END_MESSAGE_MAP()

/////////////////////////////////////////////////////////////////////////////
// CModDlg message handlers

BOOL CModDlg::OnInitDialog() 
{
	CDialog::OnInitDialog();
	m_tab.InsertItem(0,"基本信息");
	m_tab.InsertItem(1,"其他信息");
	m_tab.InsertItem(2,"联系方式");
	m_p1.Create(IDD_PAGE1,this);
	m_p2.Create(IDD_PAGE2,this);
	m_p3.Create(IDD_PAGE3,this);

	CRect rect,rt;
	m_tab.GetWindowRect(rect);//坐标系
	ScreenToClient(rect);
	m_tab.GetItemRect(0,rt);
	
	rect.top += rt.Height();
	rect.DeflateRect(3,3);
	m_p1.MoveWindow(rect,FALSE);
	m_p2.MoveWindow(rect,FALSE);
	m_p3.MoveWindow(rect,FALSE);
	return TRUE;  // return TRUE unless you set the focus to a control
	              // EXCEPTION: OCX Property Pages should return FALSE
}

void CModDlg::OnSelchangeTab(NMHDR* pNMHDR, LRESULT* pResult) 
{
	int nSel = m_tab.GetCurSel();
	CWnd* ps[] = {&m_p1,&m_p2,&m_p3};
	int i = 0;
	while(i<sizeof(ps)/sizeof(ps[0]))
		ps[i++] ->ShowWindow(i==nSel?SW_SHOW:SW_HIDE);
	*pResult = 0;
}

void CModDlg::OnOK() 
{
	m_p1.UpdateData();
	m_p2.UpdateData();
	m_p3.UpdateData();
	
	CDialog::OnOK();
}
// MainDlg.cpp : implementation file
//

#include "stdafx.h"
#include "Us.h"
#include "MainDlg.h"
#include "UsDlg.h"
#include "ModDlg.h"
#ifdef _DEBUG
#define new DEBUG_NEW
#undef THIS_FILE
static char THIS_FILE[] = __FILE__;
#endif

/////////////////////////////////////////////////////////////////////////////
// CMainDlg dialog


CMainDlg::CMainDlg(CWnd* pParent /*=NULL*/)
	: CDialog(CMainDlg::IDD, pParent)
{
	//{{AFX_DATA_INIT(CMainDlg)
		// NOTE: the ClassWizard will add member initialization here
	//}}AFX_DATA_INIT
}


void CMainDlg::DoDataExchange(CDataExchange* pDX)
{
	CDialog::DoDataExchange(pDX);
	//{{AFX_DATA_MAP(CMainDlg)
	DDX_Control(pDX, IDC_LIST, m_list);
	//}}AFX_DATA_MAP
}


BEGIN_MESSAGE_MAP(CMainDlg, CDialog)
	//{{AFX_MSG_MAP(CMainDlg)
	ON_BN_CLICKED(IDC_ADD, OnAdd)
	ON_BN_CLICKED(IDC_MOD, OnMod)
	//}}AFX_MSG_MAP
END_MESSAGE_MAP()

/////////////////////////////////////////////////////////////////////////////
// CMainDlg message handlers

void CMainDlg::OnOK() 
{
	
//	CDialog::OnOK();
}

void CMainDlg::OnAdd() 
{
	CUsDlg dlg;
	if(IDCANCEL == dlg.DoModal())
		return;
	int i = m_list.GetItemCount();
	m_list.InsertItem(i,dlg.m_p1.m_szNumb);
	m_list.SetItemText(i,1,dlg.m_p1.m_szName);
	m_list.SetItemText(i,2,dlg.m_p1.m_nSex?"女":"男");
	m_list.SetItemText(i,3,dlg.m_p2.m_birth.Format("%Y年%m月%d"));
	LPCSTR bs[]={"A","B","AB","O","其他"};
	m_list.SetItemText(i,4,bs[dlg.m_p2.m_nBlood]);
	m_list.SetItemText(i,5,dlg.m_p2.m_szHome);
	m_list.SetItemText(i,6,dlg.m_p3.m_szTel);
	m_list.SetItemText(i,7,dlg.m_p3.m_szEmail);
	m_list.SetItemText(i,8,dlg.m_p3.m_szAddr);
}

BOOL CMainDlg::OnInitDialog() 
{
	CDialog::OnInitDialog();
	m_list.InsertColumn(0,"账号",0,80);
	m_list.InsertColumn(1,"昵称",0,80);
	m_list.InsertColumn(2,"性别",0,50);
	m_list.InsertColumn(3,"生日",0,100);
	m_list.InsertColumn(4,"血型",0,50);
	m_list.InsertColumn(5,"故乡",0,100);
	m_list.InsertColumn(6,"电话",0,100);
	m_list.InsertColumn(7,"电邮",0,100);
	m_list.InsertColumn(8,"地址",0,100);
	m_list.SetExtendedStyle(LVS_EX_FULLROWSELECT|LVS_EX_GRIDLINES);
	return TRUE;  
	              
}

void CMainDlg::OnMod() 
{
	if(!m_list.GetSelectedCount())
	{
		AfxMessageBox("请选中一条信息再修改");
		return;
	}
	LPCSTR bs[] = {"A","B","AB","O","其他"};
	int nSel = m_list.GetSelectionMark();
	//m_list.GetFirstSelectedItemPosition();
	CString str ;
	CModDlg dlg;
	dlg.m_p1.m_szNumb = m_list.GetItemText(nSel,0);
	dlg.m_p1.m_szName = m_list.GetItemText(nSel,1);
	dlg.m_p1.m_nSex = m_list.GetItemText(nSel,2)=="女";
	str = m_list.GetItemText(nSel,3);
	str.Replace("年","-");
	str.Replace("月","-");
	str.Replace("日","-");
	dlg.m_p2.m_birth.ParseDateTime(str,VAR_DATEVALUEONLY);
	int i = 0;
	 str = m_list.GetItemText(nSel,4);
	while(i<sizeof(bs)/sizeof(bs[0]))
	{
		if(str == bs[i])
		{
			dlg.m_p2.m_nBlood = i;
			break;
		}
		++i;
	}
	dlg.m_p2.m_szHome = m_list.GetItemText(nSel,5);
	dlg.m_p3.m_szTel = m_list.GetItemText(nSel,6);
	dlg.m_p3.m_szEmail = m_list.GetItemText(nSel,7);
	dlg.m_p3.m_szAddr = m_list.GetItemText(nSel,8);

	if(IDCANCEL == dlg.DoModal())
		return;
	m_list.SetItemText(nSel,1,dlg.m_p1.m_szName);
	m_list.SetItemText(nSel,2,dlg.m_p1.m_nSex?"女":"男");
	m_list.SetItemText(nSel,3,dlg.m_p2.m_birth.Format("%Y年%m月%d日"));

	m_list.SetItemText(nSel,4,bs[dlg.m_p2.m_nBlood]);
	m_list.SetItemText(nSel,5,dlg.m_p2.m_szHome);
	m_list.SetItemText(nSel,6,dlg.m_p3.m_szTel);
	m_list.SetItemText(nSel,7,dlg.m_p3.m_szEmail);
	m_list.SetItemText(nSel,8,dlg.m_p3.m_szAddr);

}

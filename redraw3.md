// trDlg.cpp : implementation file
//
```cpp

#include "stdafx.h"
#include "tr.h"
#include "trDlg.h"

#ifdef _DEBUG
#define new DEBUG_NEW
#undef THIS_FILE
static char THIS_FILE[] = __FILE__;
#endif

/////////////////////////////////////////////////////////////////////////////
// CTrDlg dialog

CTrDlg::CTrDlg(CWnd* pParent /*=NULL*/)
	: CDialog(CTrDlg::IDD, pParent)
{
	m_bModify =FALSE;
	//{{AFX_DATA_INIT(CTrDlg)
		// NOTE: the ClassWizard will add member initialization here
	//}}AFX_DATA_INIT
	// Note that LoadIcon does not require a subsequent DestroyIcon in Win32
	m_hIcon = AfxGetApp()->LoadIcon(IDR_MAINFRAME);
}

void CTrDlg::DoDataExchange(CDataExchange* pDX)
{
	CDialog::DoDataExchange(pDX);
	//{{AFX_DATA_MAP(CTrDlg)
	DDX_Control(pDX, IDC_TREE, m_tree);
	DDX_Control(pDX, IDC_LIST, m_list);
	//}}AFX_DATA_MAP
}

BEGIN_MESSAGE_MAP(CTrDlg, CDialog)
	//{{AFX_MSG_MAP(CTrDlg)
	ON_WM_PAINT()
	ON_WM_QUERYDRAGICON()
	ON_NOTIFY(TVN_SELCHANGED, IDC_TREE, OnSelchangedTree)
	ON_BN_CLICKED(IDC_ADD, OnAdd)
	ON_BN_CLICKED(IDC_DEL, OnDel)
	//}}AFX_MSG_MAP
END_MESSAGE_MAP()

/////////////////////////////////////////////////////////////////////////////
// CTrDlg message handlers

BOOL CTrDlg::OnInitDialog()
{
	CDialog::OnInitDialog();
	m_list.InsertColumn(0,"工号",0,100);
	m_list.InsertColumn(1,"姓名",0,100);
	m_list.InsertColumn(2,"工资",0,100);
	m_list.SetExtendedStyle(LVS_EX_FULLROWSELECT|LVS_EX_GRIDLINES);
	m_iList.Create(16,16,ILC_COLOR32|ILC_MASK,4,4);
	CBitmap b1,b2,b3,b4;
	b1.LoadBitmap(IDB_ROOT);
	b2.LoadBitmap(IDB_COMP);
	b3.LoadBitmap(IDB_DEPT);
	b4.LoadBitmap(IDB_DEPTS);
	m_iList.Add(&b1,RGB(255,255,255));
	m_iList.Add(&b2,RGB(255,255,255));
	m_iList.Add(&b3,RGB(255,255,255));
	m_iList.Add(&b4,RGB(255,255,255));

	m_tree.SetImageList(&m_iList,TVSIL_NORMAL );
	HTREEITEM hRoot = m_tree.InsertItem("总公司",0,0); //爷爷

	HTREEITEM hItem = m_tree.InsertItem("www.baojy.com",1,1,hRoot); //伯父

	m_tree.InsertItem("行政部",2,3,hItem);
	m_tree.InsertItem("市场部",2,3,hItem);
	m_tree.InsertItem("就业部",2,3,hItem);
	m_tree.Expand(hItem,TVE_EXPAND);

	hItem = m_tree.InsertItem("www.richmain.net",1,1,hRoot); //叔叔
	m_tree.InsertItem("行政部",2,3,hItem);
	m_tree.InsertItem("人事部",2,3,hItem);
	m_tree.InsertItem("测试部",2,3,hItem);
	m_tree.InsertItem("开发部",2,3,hItem);
	m_tree.Expand(hItem,TVE_EXPAND);
	
	m_tree.Expand(hRoot,TVE_EXPAND);

	int nDept = GetDepth(hRoot);
	CString str = GetPath(hItem);
	SetIcon(m_hIcon, TRUE);			// Set big icon
	SetIcon(m_hIcon, FALSE);		// Set small icon
	
	// TODO: Add extra initialization here
	
	return TRUE;  // return TRUE  unless you set the focus to a control
}

// If you add a minimize button to your dialog, you will need the code below
//  to draw the icon.  For MFC applications using the document/view model,
//  this is automatically done for you by the framework.

void CTrDlg::OnPaint() 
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
HCURSOR CTrDlg::OnQueryDragIcon()
{
	return (HCURSOR) m_hIcon;
}

void CTrDlg::OnOK() 
{
	// TODO: Add extra validation here
	
//	CDialog::OnOK();
}

int CTrDlg::GetDepth(HTREEITEM hItem)
{
	int i = 0;
	while(hItem)
	{
		hItem = m_tree.GetParentItem(hItem);
		++i;
	}
	return i;
}

CString CTrDlg::GetPath(HTREEITEM hItem)
{
	CString str;
	while(hItem)
	{
		str = m_tree.GetItemText(hItem) + "\\" + str;
		hItem = m_tree.GetParentItem(hItem);
	}
	return str;
}

void CTrDlg::OnSelchangedTree(NMHDR* pNMHDR, LRESULT* pResult) 
{
	NM_TREEVIEW* p = (NM_TREEVIEW*)pNMHDR;
	if(m_bModify)
	{
		if(IDYES==AfxMessageBox("是否保存？",MB_YESNO))
			Save();
	}
	m_bModify = FALSE;
	HTREEITEM hItem = p->itemNew.hItem;
	CString szPath = GetPath(hItem);
	SetDlgItemText(IDC_PATH,szPath);
	Load();
	int nDept = GetDepth(hItem);
	GetDlgItem(IDC_ADD) ->EnableWindow(3==nDept);
	GetDlgItem(IDC_DEL) ->EnableWindow(3==nDept);

	*pResult = 0;
}

void CTrDlg::OnAdd() 
{
	CString str;
	int i = 0;
	int nCount = m_list.GetItemCount();
	GetDlgItemText(IDC_NUMB,str);
	while(i<nCount)
	{
		if(m_list.GetItemText(i,0) == str)
		{
			AfxMessageBox("编号已经存在！");
			return;
		}
		++i;
	}
	m_list.InsertItem(i,str);
	GetDlgItemText(IDC_NAME,str);
	m_list.SetItemText(i,1,str);
	GetDlgItemText(IDC_SALA,str);
	m_list.SetItemText(i,2,str);
	m_bModify = TRUE;

}

void CTrDlg::OnDel() 
{
	m_bModify = TRUE;
}

void CTrDlg::Save()
{
	CString szPath;
	GetDlgItemText(IDC_PATH,szPath);

	CFile file;
	if(!file.Open(szPath+"memb.dat",CFile::modeCreate|CFile::modeWrite))
	{
		AfxMessageBox("保存文件时失败");
		return;
	}

	int i = 0,nCount=m_list.GetItemCount();
	SInfo info;
	while(i<nCount)
	{
		info.nNumb = atoi(m_list.GetItemText(i,0));
		strcpy(info.sName ,m_list.GetItemText(i,1));
		info.fSala = atof(m_list.GetItemText(i,2));
		file.Write(&info,sizeof(info));
		++i;
	}
	//file.Close();
}

void CTrDlg::Load()
{
	m_list.DeleteAllItems();
	CString szPath;
	GetDlgItemText(IDC_PATH,szPath);
	int i = 0;
	CFile file;
	if(!file.Open(szPath+"memb.dat",CFile::modeRead))
		return;
	SInfo info;
	CString str;
	while(file.Read(&info,sizeof(info)) == sizeof(info))
	{
		str.Format("%d",info.nNumb);
		m_list.InsertItem(i,str);
		m_list.SetItemText(i,1,info.sName);
		str.Format("%0.2lf",info.fSala);
		m_list.SetItemText(i,2,str);
		++i;
	}
}

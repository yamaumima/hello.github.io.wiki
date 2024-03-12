// MainView.cpp : implementation file
//
```cpp
#include "stdafx.h"
#include "Sd.h"
#include "MainView.h"
#include "AddDlg.h"
#ifdef _DEBUG
#define new DEBUG_NEW
#undef THIS_FILE
static char THIS_FILE[] = __FILE__;
#endif

/////////////////////////////////////////////////////////////////////////////
// CMainView

//IMPLEMENT_DYNCREATE(CMainView, CListView)
CObject* PASCAL CMainView::CreateObject() 
{//类似于类工厂，创建本派生类的对象
	return new CMainView; 
} 
//IMPLEMENT_RUNTIMECLASS(CMainView, CListView, 0xFFFF, CMainView::CreateObject)
const  CRuntimeClass CMainView::classCMainView = 
{ 
	"CMainView", sizeof(class CMainView), 0xFFFF, CMainView::CreateObject, 
		((CRuntimeClass*)(&CListView::classCListView)),
		NULL 
}; 
CRuntimeClass* CMainView::GetRuntimeClass() const 
{ 
	return 	((CRuntimeClass*)(&CMainView::classCMainView)); 
} 

CMainView::CMainView():m_list(GetListCtrl())
{
}

CMainView::~CMainView()
{
}


BEGIN_MESSAGE_MAP(CMainView, CListView)
	//{{AFX_MSG_MAP(CMainView)
	ON_COMMAND(ID_EDIT_ADD, OnEditAdd)
	ON_COMMAND(ID_EDIT_DEL, OnEditDel)
	ON_COMMAND(ID_EDIT_MOD, OnEditMod)
	ON_NOTIFY_REFLECT(NM_DBLCLK, OnDblclk)
	ON_COMMAND(ID_FILE_OPEN, OnFileOpen)
	ON_COMMAND(ID_FILE_SAVE, OnFileSave)
	ON_COMMAND(ID_FILE_SAVE_AS, OnFileSaveAs)
	ON_WM_LBUTTONDOWN()
	//}}AFX_MSG_MAP
END_MESSAGE_MAP()

/////////////////////////////////////////////////////////////////////////////
// CMainView drawing

void CMainView::OnDraw(CDC* pDC)
{
	CDocument* pDoc = GetDocument();
	// TODO: add draw code here
}

/////////////////////////////////////////////////////////////////////////////
// CMainView diagnostics

#ifdef _DEBUG
void CMainView::AssertValid() const
{
	CListView::AssertValid();
}

void CMainView::Dump(CDumpContext& dc) const
{
	CListView::Dump(dc);
}
#endif //_DEBUG

/////////////////////////////////////////////////////////////////////////////
// CMainView message handlers

void CMainView::OnInitialUpdate() 
{//类似于对话框的OnInitDialog，在窗口未显示出来之前做初始化
	CListView::OnInitialUpdate();
	m_iList.Create(16,16,ILC_COLOR32|ILC_MASK ,8,8);
	int i = 0;
	while(i<5)
		m_iList.Add(AfxGetApp()->LoadIcon(IDI_ICON1+i++));
	m_list.SetImageList(&m_iList,LVSIL_SMALL);
	m_list.ModifyStyle(0,LVS_REPORT|LVS_SHOWSELALWAYS);
	m_list.SetExtendedStyle(LVS_EX_FULLROWSELECT |LVS_EX_GRIDLINES);
	m_list.InsertColumn(0,"工号",0,200);
	m_list.InsertColumn(1,"姓名",0,200);
	m_list.InsertColumn(2,"部门",0,200);
	m_doc.AddView(this);
	
}

void CMainView::OnEditAdd() 
{
	CAddDlg dlg;
	if(IDCANCEL == dlg.DoModal())
		return;
	int i = m_list.GetItemCount();
	m_list.InsertItem(i,dlg.m_szNumb,i%5);
	m_list.SetItemText(i,1,dlg.m_szName);
	m_list.SetItemText(i,2,dlg.m_szDept);
	m_doc.SetModifiedFlag();
}

void CMainView::OnEditDel() 
{
	if(!m_list.GetSelectedCount())
	{
		AfxMessageBox("请选中一条数据再删除！");
		return;
	}
	int nSel = m_list.GetSelectionMark();
	if(IDYES==AfxMessageBox("确定删除该记录吗？",MB_YESNO))
	{
		m_list.DeleteItem(nSel);
		m_doc.SetModifiedFlag();
	}
}

void CMainView::OnEditMod() 
{
	if(!m_list.GetSelectedCount())
	{
		AfxMessageBox("请选中一条数据再修改！");
		return;
	}
	int nSel = m_list.GetSelectionMark();
	
	CAddDlg dlg;
	dlg.m_szNumb = m_list.GetItemText(nSel,0);
	dlg.m_szName = m_list.GetItemText(nSel,1);
	dlg.m_szDept= m_list.GetItemText(nSel,2);
	dlg.m_bModify = TRUE;
	if(IDCANCEL == dlg.DoModal())
		return;
	m_list.SetItemText(nSel,0,dlg.m_szNumb)	;
	m_list.SetItemText(nSel,1,dlg.m_szName );
	m_list.SetItemText(nSel,2,dlg.m_szDept)	;
	m_doc.SetModifiedFlag();
}

void CMainView::OnDblclk(NMHDR* pNMHDR, LRESULT* pResult) 
{
	OnEditMod() ;
	*pResult = 0;
}

void CMainView::DrawItem(LPDRAWITEMSTRUCT lpDIS)
{

}
//E:\Test\aaa.fff GetPathName
//aaa.fff GetTitle
void CMainView::OnFileOpen() 
{
	if(m_doc.IsModified())
	{
		CString str=m_doc.GetTitle();
		if(str.IsEmpty())
			str = "无标题.fff";
		str = "文件 " + str + "已经改变，\n是否保存？";
		int nRet = AfxMessageBox(str,MB_YESNOCANCEL);
		if(IDCANCEL==nRet)
			return;
		if(IDYES==nRet)
			OnFileSave();
	}
	LPCSTR szFilter = "信息文件 (*.fff)|*.fff|所有文件 (*.*)|*.*||";
	CFileDialog fd(TRUE,"*.fff",NULL,OFN_HIDEREADONLY,szFilter);
	if(IDCANCEL == fd.DoModal())
		return;
	CString szFile = fd.GetPathName();
	m_doc.OnOpenDocument(szFile);
	m_doc.SetPathName(szFile);

}

void CMainView::OnFileSave() 
{
	CString szFile = m_doc.GetPathName();
	if(szFile.IsEmpty())
		OnFileSaveAs();
	else
		m_doc.OnSaveDocument(szFile);
}

void CMainView::OnFileSaveAs() 
{
	LPCSTR szFilter = "信息文件 (*.fff)|*.fff|所有文件 (*.*)|*.*||";
	CFileDialog fd(FALSE,"*.fff",NULL,OFN_OVERWRITEPROMPT,szFilter);
	if(IDCANCEL == fd.DoModal())
		return;
	CString szFile=fd.GetPathName();
	m_doc.OnSaveDocument(szFile);
	m_doc.SetPathName(szFile);

}

void CMainView::Serialize(CArchive &ar)
{
	if(ar.IsStoring())
	{
		int i = 0,nCount = m_list.GetItemCount();
		ar << nCount;
		while(i<nCount)
		{
			ar << atoi(m_list.GetItemText(i,0));
			ar << m_list.GetItemText(i,1);
			ar << m_list.GetItemText(i,2);
			++i;
		}			
	}
	else
	{
		m_list.DeleteAllItems();
		int i =0,nCount=0;
		ar >> nCount;
		int nNumb;
		CString str;
		while(i<nCount)
		{
			ar >> nNumb;
			str.Format("%d",nNumb);
			m_list.InsertItem(i,str);
			ar >> str;
			m_list.SetItemText(i,1,str);
			ar >> str;
			m_list.SetItemText(i,2,str);
			++i;
		}

	}
}

BOOL CMainView::CheckExit()
{
	if(m_doc.IsModified())
	{
		CString str=m_doc.GetTitle();
		if(str.IsEmpty())
			str = "无标题.fff";
		str = "文件 " + str + "已经改变，\n是否保存？";
		int nRet = AfxMessageBox(str,MB_YESNOCANCEL);
		if(IDCANCEL==nRet)
			return FALSE;
		if(IDYES==nRet)
			OnFileSave();
	}	
	return TRUE;
}

void CMainView::OnLButtonDown(UINT nFlags, CPoint point) 
{
	// TODO: Add your message handler code here and/or call default
	
	CListView::OnLButtonDown(nFlags, point);
}

BOOL CAddDlg::OnInitDialog() 
{
	CDialog::OnInitDialog();
	
	if(m_bModify)
	{
		SetWindowText("数据修改");
		GetDlgItem(IDC_NUMB) ->EnableWindow(FALSE);
	}
	return TRUE;  // return TRUE unless you set the focus to a control
	              // EXCEPTION: OCX Property Pages should return FALSE
}
CAddDlg::CAddDlg(CWnd* pParent /*=NULL*/)
	: CDialog(CAddDlg::IDD, pParent)
{
	m_bModify = FALSE;
	//{{AFX_DATA_INIT(CAddDlg)
	m_szName = _T("");
	m_szDept = _T("");
	m_szNumb = _T("");
	//}}AFX_DATA_INIT
}


void CAddDlg::DoDataExchange(CDataExchange* pDX)
{
	CDialog::DoDataExchange(pDX);
	//{{AFX_DATA_MAP(CAddDlg)
	DDX_Text(pDX, IDC_NAME, m_szName);
	DDX_Text(pDX, IDC_DEPT, m_szDept);
	DDX_Text(pDX, IDC_NUMB, m_szNumb);
	//}}AFX_DATA_MAP
}
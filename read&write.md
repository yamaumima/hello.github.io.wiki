```cpp
extern CQQApp theApp;

#ifdef _DEBUG
#define new DEBUG_NEW
#undef THIS_FILE
static char THIS_FILE[] = __FILE__;
#endif

/////////////////////////////////////////////////////////////////////////////
// CLoginDlg dialog


CLoginDlg::CLoginDlg(CWnd* pParent /*=NULL*/)
	: CDialog(CLoginDlg::IDD, pParent)
{
	//{{AFX_DATA_INIT(CLoginDlg)
		// NOTE: the ClassWizard will add member initialization here
	//}}AFX_DATA_INIT
}


void CLoginDlg::DoDataExchange(CDataExchange* pDX)
{
	CDialog::DoDataExchange(pDX);
	//{{AFX_DATA_MAP(CLoginDlg)
		// NOTE: the ClassWizard will add DDX and DDV calls here
	//}}AFX_DATA_MAP
}


BEGIN_MESSAGE_MAP(CLoginDlg, CDialog)
	//{{AFX_MSG_MAP(CLoginDlg)
	//}}AFX_MSG_MAP
END_MESSAGE_MAP()

/////////////////////////////////////////////////////////////////////////////
// CLoginDlg message handlers

void CLoginDlg::OnOK() 
{
	if(CheckUser())
		CDialog::OnOK();
	else
	{
		AfxMessageBox("用户名或密码错误");
		SetDlgItemText(IDC_NAME,"");
		SetDlgItemText(IDC_PASS,"");
		this ->SetFocus();
	}
}

void CLoginDlg::OnCancel() 
{
	
	CDialog::OnCancel();
}
//file.m_hFile 
//(0xffffffff) -1,4G-1 未打开文件的状态
//其他数值，一般表示已经打开了文件的状态
//读取失败大部分原因是因为文件不存在或者程序员代入的文件名是错误的。
//保存失败大部分原因是因为文件是只读的或者磁盘安全设置禁止写入。

BOOL CLoginDlg::CheckUser()
{
	CString szName,szPass;
	GetDlgItemText(IDC_NAME,szName);
	GetDlgItemText(IDC_PASS,szPass);
	szName.MakeLower();
	CFile file;
	if(!file.Open("./user.dat",CFile::modeRead))
	{
		CreateUser();
		if(!file.Open("./user.dat",CFile::modeRead))
			return FALSE;
	}
	SUser u;
	while(file.Read(&u,sizeof(u)))
	{
		if(szName == u.sName && szPass == u.sPass)
		{
			theApp.m_us = u;
			return TRUE;
		}
	}
	return FALSE;
}
````

```cpp

void CInfoDlg::OnOpen() 
{
	LPCSTR szFilter = "员工信息 (*.ifo)|*.ifo|所有文件 (*.*)|*.*||";

	CFileDialog dlg(TRUE,"ifo","C:\\*.txt", OFN_HIDEREADONLY,szFilter);
	if(IDCANCEL == dlg.DoModal())
		return;
	CString szFile = dlg.GetPathName();
	CFile file;
	if(!file.Open(szFile,CFile::modeRead|CFile::shareDenyNone))
	{
		AfxMessageBox("打开文件时失败！");
		return;
	}	
	m_list.DeleteAllItems();
	SInfo info;
	int i = 0;
	CString str;
	while(file.Read(&info,sizeof(info)) == sizeof(info))
	{
		str.Format("%d",info.nNumb);
		m_list.InsertItem(i,str);
		m_list.SetItemText(i,1,info.sName);
		m_list.SetItemText(i,2,info.sBirth);
		m_list.SetItemText(i,3,info.sDept);
		str.Format("%0.1f",info.fSala);
		m_list.SetItemText(i,4,str);

		++i;
	}
}

void CInfoDlg::OnSave() 
{
	LPCSTR szFilter = "员工信息 (*.ifo)|*.ifo|所有文件 (*.*)|*.*||";

	CFileDialog dlg(FALSE,"ifo","",  OFN_OVERWRITEPROMPT,szFilter);
	if(IDCANCEL == dlg.DoModal())
		return;
	CString szFile = dlg.GetPathName();
	CFile file;
	if(!file.Open(szFile,CFile::modeCreate|CFile::modeWrite))
	{
		AfxMessageBox("保存文件时失败！");
		return;
	}
	int i = 0,nCount = m_list.GetItemCount();
	SInfo info;
	while(i<nCount)
	{
		info.nNumb = atoi(m_list.GetItemText(i,0));
		m_list.GetItemText(i,1,info.sName,sizeof(info.sDept));
		m_list.GetItemText(i,2,info.sBirth,sizeof(info.sBirth));
		m_list.GetItemText(i,3,info.sDept,sizeof(info.sDept));
		info.fSala = (float)atof(m_list.GetItemText(i,4));
		file.Write(&info,sizeof(info));
		++i;
	}
}


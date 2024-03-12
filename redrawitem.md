```cpp

// SiDlg.cpp : implementation file
//

#include "stdafx.h"
#include "Si.h"
#include "SiDlg.h"

#ifdef _DEBUG
#define new DEBUG_NEW
#undef THIS_FILE
static char THIS_FILE[] = __FILE__;
#endif

/////////////////////////////////////////////////////////////////////////////
// CSiDlg dialog

CSiDlg::CSiDlg(CWnd* pParent /*=NULL*/)
	: CDialog(CSiDlg::IDD, pParent)
{
	//{{AFX_DATA_INIT(CSiDlg)
	//}}AFX_DATA_INIT
	// Note that LoadIcon does not require a subsequent DestroyIcon in Win32
	m_hIcon = AfxGetApp()->LoadIcon(IDR_MAINFRAME);
}

void CSiDlg::DoDataExchange(CDataExchange* pDX)
{
	CDialog::DoDataExchange(pDX);
	//{{AFX_DATA_MAP(CSiDlg)
	DDX_Control(pDX, IDC_CANCEL, m_close);
	DDX_Control(pDX, IDC_NATION, m_comb);
	DDX_Control(pDX, IDC_LIST, m_list);
	//}}AFX_DATA_MAP
}

BEGIN_MESSAGE_MAP(CSiDlg, CDialog)
	//{{AFX_MSG_MAP(CSiDlg)
	ON_WM_PAINT()
	ON_WM_QUERYDRAGICON()
	ON_WM_DRAWITEM()
	ON_WM_MEASUREITEM()
	ON_BN_CLICKED(IDC_ADD, OnAdd)
	ON_BN_CLICKED(IDC_CANCEL, OnCancel)
	ON_WM_CREATE()
	//}}AFX_MSG_MAP
END_MESSAGE_MAP()

/////////////////////////////////////////////////////////////////////////////
// CSiDlg message handlers

BOOL CSiDlg::OnInitDialog()
{
	CDialog::OnInitDialog();
	m_list.SetExtendedStyle(LVS_EX_FULLROWSELECT|LVS_EX_GRIDLINES);
	m_close.LoadBitmaps(IDB_CLOSE1,IDB_CLOSE3,IDB_CLOSE2);
	m_iList.Create(16,16,ILC_COLOR32|ILC_MASK,6,6);
	m_hList.Create(16,16,ILC_COLOR32|ILC_MASK,6,6);
	int i = 0;
	while(i<5)
		m_iList.Add(AfxGetApp() ->LoadIcon(IDI_KOR+i++));

	m_list.SetImageList(&m_iList,LVSIL_SMALL);
	m_list.InsertColumn(0,"编号",0,140);
	m_list.InsertColumn(1,"姓名",0,140);
	m_list.InsertColumn(2,"国籍",0,140);
	AddLBText("韩国",0);
	AddLBText("日本",1);
	AddLBText("美国",2);
	AddLBText("加拿大",3);
	AddLBText("英国",4);
	m_comb.SetCurSel(0);
	//  when the application's main window is not a dialog
	SetIcon(m_hIcon, TRUE);			// Set big icon
	SetIcon(m_hIcon, FALSE);		// Set small icon
	
	// TODO: Add extra initialization here
	
	return TRUE;  // return TRUE  unless you set the focus to a control
}

// If you add a minimize button to your dialog, you will need the code below
//  to draw the icon.  For MFC applications using the document/view model,
//  this is automatically done for you by the framework.

void CSiDlg::OnPaint() 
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
HCURSOR CSiDlg::OnQueryDragIcon()
{
	return (HCURSOR) m_hIcon;
}

void CSiDlg::OnDrawItem(int nID, LPDRAWITEMSTRUCT lpDIS) 
{
	TRACE("nID=%d\n",nID);
	if(nID==IDC_CANCEL)
	{
		CDialog::OnDrawItem(nID, lpDIS);
		return;
	}
	switch(lpDIS ->CtlType)
	{
	case ODT_BUTTON:

		DrawButton(lpDIS);
		break;
	case ODT_COMBOBOX:
		DrawCombo(lpDIS);
		break;
	case ODT_LISTVIEW:
		DrawList(lpDIS);
		break;
	}
//	CDialog::OnDrawItem(nIDCtl, lpDrawItemStruct);
}

void CSiDlg::OnMeasureItem(int nIDCtl, LPMEASUREITEMSTRUCT lpMeasureItemStruct) 
{
	
	//CDialog::OnMeasureItem(nIDCtl, lpMeasureItemStruct);
}

void CSiDlg::DrawButton(LPDRAWITEMSTRUCT lpDIS)
{
	CDC dc;

	dc.Attach(lpDIS ->hDC);
	//switch(lpDIS ->CtlID)
	dc.SetTextColor(RGB(0,128,0));
	CRect rect(lpDIS ->rcItem);
	dc.SelectStockObject(LTGRAY_BRUSH);
	dc.FillSolidRect(rect,GetSysColor(COLOR_BTNFACE));
	
	if(lpDIS ->itemState & ODS_SELECTED)
	{
		dc.DrawEdge(rect,BDR_SUNKENINNER,BF_RECT);
		rect.OffsetRect(1,1);
	}
	else
		dc.DrawEdge(rect,BDR_RAISEDINNER,BF_RECT);
	
	//dc.DrawIcon(rect.left,rect.top,m_hIcon);
	int n = rect.Height();
	n = (n - 16)/2;
	if(lpDIS ->itemState & ODS_SELECTED)
		n += 1;
	HICON hIcon = NULL;
	switch(lpDIS ->CtlID)
	{
	case IDC_ADD:
		hIcon = AfxGetApp() ->LoadIcon(IDI_ADD);
		break;
	case IDC_DEL:
		hIcon = AfxGetApp() ->LoadIcon(IDI_DEL);
		break;
	case IDC_MOD:
		hIcon = AfxGetApp() ->LoadIcon(IDI_MOD);
		break;
	}
	DrawIconEx(lpDIS ->hDC,n,n,hIcon,16,16,0,0,DI_NORMAL);
	CString str;
	GetDlgItemText(lpDIS ->CtlID,str);
	dc.SetBkMode(TRANSPARENT);
	CRect rc = rect;
	rc.left = n;
	dc.DrawText(str,rc,DT_CENTER|DT_VCENTER|DT_SINGLELINE );
	
	if(lpDIS ->itemState & ODS_FOCUS)
	{
		rect.DeflateRect(2,2);
		dc.DrawFocusRect(rect);
	}
	
	dc.Detach();
}

void CSiDlg::DrawCombo(LPDRAWITEMSTRUCT lpDIS)
{
//	ASSERT(m_pImageList != NULL);
	if(lpDIS ->itemID == -1)
		return;
	CDC* pDC = CDC::FromHandle(lpDIS ->hDC);
	CRect rect (lpDIS ->rcItem);
	
	pDC ->SetBkMode(TRANSPARENT);
	CString str;
	GetLBText(lpDIS ->itemID,str);
	int nImage= GetImage(lpDIS ->itemID);

	if(ODS_SELECTED & lpDIS ->itemState )
	{//选中状态
		pDC ->SetTextColor(GetSysColor(COLOR_HIGHLIGHTTEXT));
		pDC ->FillSolidRect(rect,GetSysColor(COLOR_HIGHLIGHT));
		if(lpDIS ->itemAction & ODA_FOCUS)
			pDC ->DrawFocusRect(rect);
	}
	else
	{//普通状态
		pDC ->SetTextColor(GetSysColor(COLOR_WINDOWTEXT));
		pDC ->FillSolidRect(rect,GetSysColor(COLOR_WINDOW));
	}
//	HICON hIcon = m_pImageList ->ExtractIcon( nImage);
	int n = rect.Height();
	n = (n-16)/2;
	if(ODS_COMBOBOXEDIT & lpDIS ->itemState )
		m_iList.Draw(pDC ,nImage,CPoint(4,rect.top),ILD_TRANSPARENT);
	else
		m_iList.Draw(pDC ,nImage,CPoint(2,rect.top),ILD_TRANSPARENT);
	rect.left = n+24;
	pDC ->DrawText(str,rect,DT_VCENTER|DT_SINGLELINE);
}

void CSiDlg::AddLBText(CString szText, UINT nImage)
{
	SData *pData = new SData;
	pData ->nImage=nImage;
	pData ->szText=szText;
	int nCount = m_comb.GetCount();
	m_comb.AddString("");
	m_comb.SetItemData(nCount,(DWORD)pData);
}

void CSiDlg::GetLBText(int nItem, CString &str)
{
	ASSERT(nItem< m_comb.GetCount());
	SData* pData = (SData*)m_comb.GetItemData(nItem);

	str= pData ->szText;
}

int CSiDlg::GetImage(int nItem)
{
	ASSERT(nItem< m_comb.GetCount());
	SData* pData = (SData*)m_comb.GetItemData(nItem);

	return pData ->nImage;
}

void CSiDlg::DrawList(LPDRAWITEMSTRUCT lpDIS)
{

}

void CSiDlg::OnAdd() 
{
	CString str;
	GetDlgItemText(IDC_NUMB,str);	
	int i = m_list.GetItemCount();
	m_list.InsertItem(i,str,m_comb.GetCurSel());
	GetDlgItemText(IDC_NAME,str);
	m_list.SetItemText(i,1,str);

	//m_comb.GetWindowText(str);
	int nSel = m_comb.GetCurSel();
	GetLBText(nSel,str);
	m_list.SetItemText(i,2,str);	
}

void CSiDlg::OnCancel() 
{
	EndDialog(IDCANCEL);	
}

int CSiDlg::OnCreate(LPCREATESTRUCT lpCreateStruct) 
{
	if (CDialog::OnCreate(lpCreateStruct) == -1)
		return -1;
	CWnd* p = GetDlgItem(IDC_CANCEL);
	
	
	return 0;
}
```
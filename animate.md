```cpp
// AnDlg.cpp : implementation file
//

#include "stdafx.h"
#include "An.h"
#include "AnDlg.h"
#include "MemDC.h"
#ifdef _DEBUG
#define new DEBUG_NEW
#undef THIS_FILE
static char THIS_FILE[] = __FILE__;
#endif

/////////////////////////////////////////////////////////////////////////////
// CAnDlg dialog

CAnDlg::CAnDlg(CWnd* pParent /*=NULL*/)
	: CDialog(CAnDlg::IDD, pParent)
{
	//{{AFX_DATA_INIT(CAnDlg)
		// NOTE: the ClassWizard will add member initialization here
	//}}AFX_DATA_INIT
	// Note that LoadIcon does not require a subsequent DestroyIcon in Win32
	m_hIcon = AfxGetApp()->LoadIcon(IDR_MAINFRAME);
}

void CAnDlg::DoDataExchange(CDataExchange* pDX)
{
	CDialog::DoDataExchange(pDX);
	//{{AFX_DATA_MAP(CAnDlg)
		// NOTE: the ClassWizard will add DDX and DDV calls here
	//}}AFX_DATA_MAP
}

BEGIN_MESSAGE_MAP(CAnDlg, CDialog)
	//{{AFX_MSG_MAP(CAnDlg)
	ON_WM_PAINT()
	ON_WM_QUERYDRAGICON()
	ON_WM_TIMER()
	ON_WM_NCPAINT()
	//}}AFX_MSG_MAP
END_MESSAGE_MAP()

/////////////////////////////////////////////////////////////////////////////
// CAnDlg message handlers

BOOL CAnDlg::OnInitDialog()
{
	CDialog::OnInitDialog();
	int i = 0;
	CString str;
	while(i<COUNT)
	{
		str.Format("./dogs/%03d.bmp",i+1);

		m_dc[i].LoadBitmap(str);
		++i;
	}
	// Set the icon for this dialog.  The framework does this automatically
	//  when the application's main window is not a dialog
	SetIcon(m_hIcon, TRUE);			// Set big icon
	SetIcon(m_hIcon, FALSE);		// Set small icon
	
	SetTimer(0,256,NULL);	
	return TRUE;  // return TRUE  unless you set the focus to a control
}

// If you add a minimize button to your dialog, you will need the code below
//  to draw the icon.  For MFC applications using the document/view model,
//  this is automatically done for you by the framework.

void CAnDlg::OnPaint() 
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
HCURSOR CAnDlg::OnQueryDragIcon()
{
	return (HCURSOR) m_hIcon;
}

void CAnDlg::OnTimer(UINT nIDEvent) 
{
	static int i = 1;//全局区的静态变量
	CClientDC dc(this);
	dc.BitBlt(0,0,m_dc[i].GetWidth(),m_dc[i].GetHeight(),&m_dc[i],0,0,SRCCOPY);
	if(++i>12)
		i=1;

	CDialog::OnTimer(nIDEvent);
}

void CAnDlg::OnNcPaint() 
{
}
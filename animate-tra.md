```#include "stdafx.h"
#include "Tra.h"
#include "TraDlg.h"

#ifdef _DEBUG
#define new DEBUG_NEW
#undef THIS_FILE
static char THIS_FILE[] = __FILE__;
#endif

/////////////////////////////////////////////////////////////////////////////
// CTraDlg dialog

CTraDlg::CTraDlg(CWnd* pParent /*=NULL*/)
	: CDialog(CTraDlg::IDD, pParent)
{
	//{{AFX_DATA_INIT(CTraDlg)
		// NOTE: the ClassWizard will add member initialization here
	//}}AFX_DATA_INIT
	// Note that LoadIcon does not require a subsequent DestroyIcon in Win32
	m_hIcon = AfxGetApp()->LoadIcon(IDR_MAINFRAME);
}

void CTraDlg::DoDataExchange(CDataExchange* pDX)
{
	CDialog::DoDataExchange(pDX);
	//{{AFX_DATA_MAP(CTraDlg)
		// NOTE: the ClassWizard will add DDX and DDV calls here
	//}}AFX_DATA_MAP
}

BEGIN_MESSAGE_MAP(CTraDlg, CDialog)
	//{{AFX_MSG_MAP(CTraDlg)
	ON_WM_PAINT()
	ON_WM_QUERYDRAGICON()
	//}}AFX_MSG_MAP
END_MESSAGE_MAP()

/////////////////////////////////////////////////////////////////////////////
// CTraDlg message handlers

BOOL CTraDlg::OnInitDialog()
{
	CDialog::OnInitDialog();
	m_dc.LoadBitmap(IDB_TEST);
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

void CTraDlg::OnPaint() 
{
	CPaintDC dc(this); 
	int cx = m_dc.GetWidth();
	int cy = m_dc.GetHeight();
	m_dc.SetStretchBltMode(COLORONCOLOR);
	dc.BitBlt(0,0,cx,cy,&m_dc,0,0,SRCCOPY);
	m_dc.BitTrans(20,20,cx,cy,&dc,0,0,RGB(255,0,255));
	m_dc.StretchTrans(180,0,cx*2,cy*2,&dc,0,0,cx,cy,RGB(255,0,255));
}

// The system calls this to obtain the cursor to display while the user drags
//  the minimized window.
HCURSOR CTraDlg::OnQueryDragIcon()
{
	return (HCURSOR) m_hIcon;
}
#ifndef __MEM_DC__H__
#define __MEM_DC__H__
//防止重复编译
class CMemDC : public CDC
{
	CSize m_size;
public:
	~CMemDC()
	{
		DeleteDC();
	}
	CMemDC()
	{
		m_size.cx = m_size.cy=0;
	}
	CMemDC(UINT nBitmap,CDC* pDC=NULL)
	{
		LoadBitmap(nBitmap,pDC);
	}
	CMemDC(LPCSTR szFile,CDC* pDC=NULL)
	{
		LoadBitmap(szFile,pDC);
	}
	CMemDC(int cx,int cy,CDC* pDC=NULL)
	{
		Create(cx,cy,pDC);
	}
	BOOL DeleteDC()
	{
		if(!GetSafeHdc())
			return FALSE;
		CBitmap* pBitmap = GetCurrentBitmap();
		if(pBitmap)
			pBitmap ->DeleteObject();
		return CDC::DeleteDC();
	}
	int GetWidth(){return m_size.cx;}
	int GetHeight(){return m_size.cy;}
	BOOL Create(int cx,int cy,CDC* pDC=NULL)
	{//创建空白位图
		CBitmap bmp;
		if(!bmp.CreateCompatibleBitmap(pDC,cx,cy))
			return FALSE;
		m_size.cx = cx;
		m_size.cy = cy;
		CreateCompatibleDC(pDC);
		SelectObject(&bmp);

		return TRUE;
	}
	BOOL LoadBitmap(UINT nBitmap,CDC* pDC=NULL)
	{//进程内位图资源加载
		CBitmap bmp;
		if(!bmp.LoadBitmap(nBitmap))
			return FALSE;
		BITMAP bm;
		bmp.GetBitmap(&bm);
		m_size.cx = bm.bmWidth;
		m_size.cy = bm.bmHeight;
		CreateCompatibleDC(pDC);
		SelectObject(&bmp);	
		return TRUE;
	}
	BOOL LoadBitmap(LPCSTR szFile,CDC* pDC=NULL)
	{//进程外位图图片文件加载
		HBITMAP hBitmap = (HBITMAP)LoadImage(NULL,szFile,IMAGE_BITMAP,
			0,0,LR_LOADFROMFILE);
		if(!hBitmap)
			return FALSE;
		BITMAP bm;
		GetObject(hBitmap,sizeof(bm),&bm);
		m_size.cx = bm.bmWidth;
		m_size.cy = bm.bmHeight;
		CreateCompatibleDC(pDC);
		SelectObject(hBitmap);	
		return TRUE;
	}

	void BitTrans(
		int nXDest,		// 目标起点X
        int nYDest,		// 目标起点Y
        int nWidthDest,	// 目标宽度
        int nHeightDest,// 目标高度
		CDC* pDC,		// 目标DC
        int nXSrc,		// 来源起点X
        int nYSrc,		// 来源起点Y
        COLORREF crTrans// 透明色
        )
	{
		CMemDC dcImage(nWidthDest, nHeightDest,pDC);//临时DC
		CBitmap bmpMask;
		bmpMask.CreateBitmap(nWidthDest, nHeightDest, 1, 1, NULL); 
		// 创建单色掩码位图
		CDC dcMask;//掩码DC 
		dcMask.CreateCompatibleDC(pDC);
		dcMask.SelectObject(bmpMask);
		//将载入位图的内存DC中的位图，拷贝到临时DC中
		dcImage.BitBlt( 0, 0, nWidthDest, nHeightDest, this, nXSrc, nYSrc, SRCCOPY);
		
		// 设置临时DC的透明色
		dcImage.SetBkColor(crTrans);
		//掩码DC的透明区域为白色其它区域为黑色
		dcMask.BitBlt(0, 0, nWidthDest, nHeightDest, &dcImage, 0, 0, SRCCOPY);
		
		//临时DC透明区域为黑色，其它区域保持不变
		dcImage.SetBkColor(RGB(0,0,0));
		dcImage.SetTextColor(RGB(255,255,255));
		dcImage.BitBlt( 0, 0, nWidthDest, nHeightDest, &dcMask, 0, 0, SRCAND);
		
		// 目标DC透明部分保持屏幕不变，其它部分变成黑色
		pDC ->SetBkColor(RGB(255,255,255));
		pDC ->SetTextColor(RGB(0,0,0));
		pDC ->BitBlt(nXDest, nYDest, nWidthDest, nHeightDest, &dcMask, 0, 0, SRCAND);
		pDC ->BitBlt(nXDest, nYDest, nWidthDest, nHeightDest, &dcImage, 0, 0, SRCPAINT);
	} 

	void StretchTrans(
		int nXDest,			// 目标起点X
		int nYDest,			// 目标起点Y
		int nWidthDest,     // 目标宽度
		int nHeightDest,    // 目标高度
		CDC* pDC,			// 目标DC
		int nXSrc,			// 来源起点X
		int nYSrc,			// 来源起点Y
		int nWidthSrc,		// 来源宽度
		int nHeightSrc,		// 来源高度
		COLORREF crTrans	// 透明色
		)
	{
		CMemDC dcImage(nWidthDest, nHeightDest,pDC);//临时DC
		CBitmap bmpMask;
		// 创建单色掩码位图
		bmpMask.CreateBitmap(nWidthDest, nHeightDest, 1, 1, NULL);
		CDC dcMask;
		dcMask.CreateCompatibleDC(pDC);
		dcMask.SelectObject(bmpMask);
	
		// 将载入位图的内存DC中的位图，拷贝到临时DC中
		if (nWidthDest == nWidthSrc && nHeightDest == nHeightSrc)
			dcImage.BitBlt(0, 0, nWidthDest, nHeightDest, this, nXSrc, nYSrc, SRCCOPY);
		else
			dcImage.StretchBlt(0, 0, nWidthDest, nHeightDest, 
				this, nXSrc, nYSrc, nWidthSrc, nHeightSrc, SRCCOPY);
		
		// 设置临时DC的透明色
		dcImage.SetBkColor( crTrans);
		//掩码DC的透明区域为白色其它区域为黑色
		dcMask.BitBlt(0,0,nWidthDest, nHeightDest,&dcImage,0,0,SRCCOPY);
		
		//临时DC透明区域为黑色，其它区域保持不变
		dcImage.SetBkColor(RGB(0,0,0));
		dcImage.SetTextColor(RGB(255,255,255));
		dcImage.BitBlt(0, 0, nWidthDest, nHeightDest, &dcMask, 0, 0, SRCAND);
		
		// 目标DC透明部分保持屏幕不变，其它部分变成黑色
		pDC ->SetBkColor(RGB(255,255,255));
		pDC ->SetTextColor(RGB(0,0,0));
		pDC ->BitBlt(nXDest, nYDest, nWidthDest, nHeightDest, &dcMask, 0, 0, SRCAND);
		pDC ->BitBlt(nXDest, nYDest, nWidthDest, nHeightDest, &dcImage, 0, 0, SRCPAINT);
	}	
};

#endif
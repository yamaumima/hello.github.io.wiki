```cpp


// BotView.cpp : implementation file
//

#include "stdafx.h"
#include "ss.h"
#include "BotView.h"

#ifdef _DEBUG
#define new DEBUG_NEW
#undef THIS_FILE
static char THIS_FILE[] = __FILE__;
#endif

/////////////////////////////////////////////////////////////////////////////
// CBotView

IMPLEMENT_DYNCREATE(CBotView, CHtmlView)

CBotView::CBotView()
{
	theApp.m_pBotView = this;
	//{{AFX_DATA_INIT(CBotView)
		// NOTE: the ClassWizard will add member initialization here
	//}}AFX_DATA_INIT
}

CBotView::~CBotView()
{
}

void CBotView::DoDataExchange(CDataExchange* pDX)
{
	CHtmlView::DoDataExchange(pDX);
	//{{AFX_DATA_MAP(CBotView)
		// NOTE: the ClassWizard will add DDX and DDV calls here
	//}}AFX_DATA_MAP
}


BEGIN_MESSAGE_MAP(CBotView, CHtmlView)
	//{{AFX_MSG_MAP(CBotView)
		// NOTE - the ClassWizard will add and remove mapping macros here.
	//}}AFX_MSG_MAP
END_MESSAGE_MAP()

/////////////////////////////////////////////////////////////////////////////
// CBotView diagnostics

#ifdef _DEBUG
void CBotView::AssertValid() const
{
	CHtmlView::AssertValid();
}

void CBotView::Dump(CDumpContext& dc) const
{
	CHtmlView::Dump(dc);
}
#endif //_DEBUG

/////////////////////////////////////////////////////////////////////////////
// CBotView message handlers

void CBotView::OnInitialUpdate() 
{
	static int i = 0;
	if(i++)return;
	Navigate2(_T("about:blank"),NULL,NULL);
}

BOOL CBotView::PreCreateWindow(CREATESTRUCT& cs) 
{
	CHtmlView::PreCreateWindow(cs);
	cs.dwExStyle = 0;
	return TRUE;
}
```
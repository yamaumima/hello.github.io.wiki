```cpp
#include "stdafx.h"
#include "Sil.h"
#include "ListCtrlEx.h"

#ifdef _DEBUG
#define new DEBUG_NEW
#undef THIS_FILE
static char THIS_FILE[] = __FILE__;
#endif

/////////////////////////////////////////////////////////////////////////////
// CListCtrlEx

CListCtrlEx::CListCtrlEx()
{
	int m_nSort = -1;
}

CListCtrlEx::~CListCtrlEx()
{
}


BEGIN_MESSAGE_MAP(CListCtrlEx, CListCtrl)
	//{{AFX_MSG_MAP(CListCtrlEx)
		// NOTE - the ClassWizard will add and remove mapping macros here.
	//}}AFX_MSG_MAP
END_MESSAGE_MAP()

/////////////////////////////////////////////////////////////////////////////
// CListCtrlEx message handlers
void CListCtrlEx::DrawItem(LPDRAWITEMSTRUCT lpDIS)
{
	CDC dc;
	dc.Attach(lpDIS ->hDC);
	CRect rect = lpDIS ->rcItem,rc;
	int nItem = lpDIS ->itemID;
	CHeaderCtrl* pHeader = GetHeaderCtrl();
	int i = 0,nCount =pHeader ->GetItemCount();

	while(i<nCount)
	{
		pHeader ->GetItemRect(i,rc);
		rc.top = rect.top;
		rc.bottom = rect.bottom;
		DrawBack(&dc,rc,lpDIS,i);
		rc.left += 2;
		if(!i) //i==0
		{
			DrawImage(&dc,rc,nItem);
			rc.left +=18;
		}
		dc.DrawText(GetItemText(nItem,i),rc,DT_VCENTER|DT_SINGLELINE);
		//TRACE("nItem=%d,left = %d,right=%d,top=%d,bottom=%d\n",nItem,rc.left,rc.right,rc.top,rc.bottom);
		++i;
	}
	if(lpDIS->itemState & ODS_FOCUS)
		dc.DrawFocusRect(rect);
	dc.Detach();
}

void CListCtrlEx::DrawImage(CDC *pDC, CRect &rc, int nItem)
{
	LVITEM lvi= {LVIF_IMAGE};
	lvi.iItem = nItem;
	GetItem(&lvi);
	CImageList* pImageList = GetImageList(LVSIL_SMALL);
	pImageList ->Draw(pDC,lvi.iImage,rc.TopLeft(),ILD_TRANSPARENT);
}

void CListCtrlEx::DrawBack(CDC *pDC, CRect &rc, LPDRAWITEMSTRUCT lpDIS,int nSort)
{
	int nItem = lpDIS ->itemID;
	if(ODS_SELECTED & lpDIS ->itemState)
	{//选中状态
		pDC->FillSolidRect(rc,GetSysColor(COLOR_HIGHLIGHT));
		pDC->SetTextColor(GetSysColor(COLOR_HIGHLIGHTTEXT));
	}
	else
	{
		if(m_nSort == nSort)
		{
			if(nItem%2)
				pDC->FillSolidRect(rc,RGB(145,180,222));
			else
				pDC->FillSolidRect(rc,RGB(233,233,233));
		}
		else
		{
			if(nItem%2)
				pDC->FillSolidRect(rc,RGB(165,203,247));
			else
				pDC->FillSolidRect(rc,RGB(255,255,255));
		}

		pDC->SetTextColor(GetSysColor(COLOR_WINDOWTEXT));

	}
}


```



```cpp
// ButtonEx.cpp : implementation file
//

#include "stdafx.h"
#include "Sil.h"
#include "ButtonEx.h"

#ifdef _DEBUG
#define new DEBUG_NEW
#undef THIS_FILE
static char THIS_FILE[] = __FILE__;
#endif

/////////////////////////////////////////////////////////////////////////////
// CButtonEx

CButtonEx::CButtonEx()
{
}

CButtonEx::~CButtonEx()
{
}


BEGIN_MESSAGE_MAP(CButtonEx, CButton)
	//{{AFX_MSG_MAP(CButtonEx)
	ON_WM_CREATE()
	//}}AFX_MSG_MAP
END_MESSAGE_MAP()

/////////////////////////////////////////////////////////////////////////////
// CButtonEx message handlers

void CButtonEx::DrawItem(LPDRAWITEMSTRUCT lpDIS) 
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

	DrawIconEx(lpDIS ->hDC,n,n,m_hIcon,16,16,0,0,DI_NORMAL);
	CString str;
	GetWindowText(str);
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



HICON CButtonEx::SetIcon(HICON hIcon)
{
	HICON hOld = m_hIcon;

	m_hIcon = hIcon;
	return hOld;
}

void CButtonEx::SetIcon(UINT nID)
{
	m_hIcon = AfxGetApp() ->LoadIcon(nID);
}

int CButtonEx::OnCreate(LPCREATESTRUCT lpCreateStruct) 
{
	if (CButton::OnCreate(lpCreateStruct) == -1)
		return -1;
	
	// TODO: Add your specialized creation code here
	
	return 0;
}


```

```cpp

// ComboEx.cpp : implementation file
//

#include "stdafx.h"
#include "Sil.h"
#include "ComboEx.h"

#ifdef _DEBUG
#define new DEBUG_NEW
#undef THIS_FILE
static char THIS_FILE[] = __FILE__;
#endif

/////////////////////////////////////////////////////////////////////////////
// CComboEx

CComboEx::CComboEx()
{
	m_pImageList = NULL;
}

CComboEx::~CComboEx()
{
}


BEGIN_MESSAGE_MAP(CComboEx, CComboBox)
	//{{AFX_MSG_MAP(CComboEx)
	ON_WM_DESTROY()
	//}}AFX_MSG_MAP
END_MESSAGE_MAP()

/////////////////////////////////////////////////////////////////////////////
// CComboEx message handlers

void CComboEx::DrawItem(LPDRAWITEMSTRUCT lpDIS) 
{
	if(-1 == lpDIS ->itemID)
		return;

	ASSERT(m_pImageList != NULL);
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
		m_pImageList ->Draw(pDC ,nImage,CPoint(4,rect.top),ILD_TRANSPARENT);
	else
		m_pImageList ->Draw(pDC ,nImage,CPoint(2,rect.top),ILD_TRANSPARENT);
	rect.left = n+24;
	pDC ->DrawText(str,rect,DT_VCENTER|DT_SINGLELINE);
	
}

void CComboEx::AddItem(LPCSTR szText, int nImage)
{
	SData* pData = new SData;
	pData ->nImage = nImage;
	pData ->szText = szText;
	int i = GetCount();
	AddString("");
	SetItemData(i,(DWORD)pData);
}

CImageList* CComboEx::SetImageList(CImageList *pImageList)
{
	CImageList* pOld = m_pImageList;
	m_pImageList = pImageList;
	return pOld;
}

void CComboEx::GetLBText(int nIndex, CString &rString) const
{//只读函数
	ASSERT(nIndex < GetCount());
	SData* pData = (SData*)GetItemData(nIndex);

	rString = pData ->szText;
}



int CComboEx::GetImage(int nItem)
{
	ASSERT(nItem< GetCount());
	SData* pData = (SData*)GetItemData(nItem);

	return pData ->nImage;
	
}

void CComboEx::MeasureItem(LPMEASUREITEMSTRUCT lpMIS) 
{
//	lpMIS ->itemHeight = 30;
}

void CComboEx::OnDestroy() 
{
	CComboBox::OnDestroy();
	SData* pData = NULL;
	int i = GetCount();
	while(i--)
		delete (SData*)GetItemData(i);
}

```
```cpp
#include "stdafx.h"
#include "Sil.h"
#include "ListCtrlEx.h"

#ifdef _DEBUG
#define new DEBUG_NEW
#undef THIS_FILE
static char THIS_FILE[] = __FILE__;
#endif

/////////////////////////////////////////////////////////////////////////////
// CListCtrlEx

CListCtrlEx::CListCtrlEx()
{
	int m_nSort = -1;
}

CListCtrlEx::~CListCtrlEx()
{
}


BEGIN_MESSAGE_MAP(CListCtrlEx, CListCtrl)
	//{{AFX_MSG_MAP(CListCtrlEx)
		// NOTE - the ClassWizard will add and remove mapping macros here.
	//}}AFX_MSG_MAP
END_MESSAGE_MAP()

/////////////////////////////////////////////////////////////////////////////
// CListCtrlEx message handlers
void CListCtrlEx::DrawItem(LPDRAWITEMSTRUCT lpDIS)
{
	CDC dc;
	dc.Attach(lpDIS ->hDC);
	CRect rect = lpDIS ->rcItem,rc;
	int nItem = lpDIS ->itemID;
	CHeaderCtrl* pHeader = GetHeaderCtrl();
	int i = 0,nCount =pHeader ->GetItemCount();

	while(i<nCount)
	{
		pHeader ->GetItemRect(i,rc);
		rc.top = rect.top;
		rc.bottom = rect.bottom;
		DrawBack(&dc,rc,lpDIS,i);
		rc.left += 2;
		if(!i) //i==0
		{
			DrawImage(&dc,rc,nItem);
			rc.left +=18;
		}
		dc.DrawText(GetItemText(nItem,i),rc,DT_VCENTER|DT_SINGLELINE);
		//TRACE("nItem=%d,left = %d,right=%d,top=%d,bottom=%d\n",nItem,rc.left,rc.right,rc.top,rc.bottom);
		++i;
	}
	if(lpDIS->itemState & ODS_FOCUS)
		dc.DrawFocusRect(rect);
	dc.Detach();
}

void CListCtrlEx::DrawImage(CDC *pDC, CRect &rc, int nItem)
{
	LVITEM lvi= {LVIF_IMAGE};
	lvi.iItem = nItem;
	GetItem(&lvi);
	CImageList* pImageList = GetImageList(LVSIL_SMALL);
	pImageList ->Draw(pDC,lvi.iImage,rc.TopLeft(),ILD_TRANSPARENT);
}

void CListCtrlEx::DrawBack(CDC *pDC, CRect &rc, LPDRAWITEMSTRUCT lpDIS,int nSort)
{
	int nItem = lpDIS ->itemID;
	if(ODS_SELECTED & lpDIS ->itemState)
	{//选中状态
		pDC->FillSolidRect(rc,GetSysColor(COLOR_HIGHLIGHT));
		pDC->SetTextColor(GetSysColor(COLOR_HIGHLIGHTTEXT));
	}
	else
	{
		if(m_nSort == nSort)
		{
			if(nItem%2)
				pDC->FillSolidRect(rc,RGB(145,180,222));
			else
				pDC->FillSolidRect(rc,RGB(233,233,233));
		}
		else
		{
			if(nItem%2)
				pDC->FillSolidRect(rc,RGB(165,203,247));
			else
				pDC->FillSolidRect(rc,RGB(255,255,255));
		}

		pDC->SetTextColor(GetSysColor(COLOR_WINDOWTEXT));

	}
}

```


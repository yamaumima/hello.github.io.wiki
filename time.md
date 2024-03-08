```cpp
CMyTime::CMyTime()
{

}

CMyTime::~CMyTime()
{

}

long CMyTime::GetCurrentTime()
{
	return this->m_time = time(NULL);
	
}
//函数尾部带const表示只读函数，禁止修改类成员变量
int CMyTime::GetYear() const
{
	struct tm* pTime = localtime(&m_time);

	//m_time = 124567;
	return pTime ->tm_year+1900;
}

#include "MyTime.h"
int APIENTRY WinMain(HINSTANCE hInstance,
                     HINSTANCE hPrevInstance,
                     LPSTR     lpCmdLine,
                     int       nCmdShow)
{
	CMyTime      t; 
		t.GetCurrentTime();
	int nYear = t.GetYear();
 	//CTime time;
/*	time_t tt = time(NULL);
	tm * pTime = localtime(&tt);
	int nYear = pTime ->tm_year+1900;
	int nMonth = pTime ->tm_mon+1;
	int nDay = pTime ->tm_mday;
	int nHour = pTime ->tm_hour;
	int nMin = pTime ->tm_min;
	int nSec = pTime ->tm_sec;
	char s[200];
	sprintf(s,"当前时间是：%d年%02d月%02d日 %02d:%02d:%02d",
		nYear,nMonth,nDay,nHour,nMin,nSec);
	MessageBox(NULL,s,"提示",0);*/
	char s[20];
	sprintf(s,"当前时间是：%d ",
		nYear);
	MessageBox(NULL,s,"提示",0);
	return 0;
}
//////////////////////////////////////////////////////////////////////

#if !defined(AFX_MYTIME_H__A7F50C7B_E6B7_4ED5_BB03_E00EB9935406__INCLUDED_)
#define AFX_MYTIME_H__A7F50C7B_E6B7_4ED5_BB03_E00EB9935406__INCLUDED_

#if _MSC_VER > 1000
#pragma once
#endif // _MSC_VER > 1000
//面向对象（C++）特点：抽象，封装和派生，（多态）
#include <time.h>
class CMyTime  
{
	time_t m_time;
public:
	int GetYear() const;
 long GetCurrentTime();
	CMyTime();
	~CMyTime();

};

#endif // !defined(AFX_MYTIME_H__A7F50C7B_E6B7_4ED5_BB03_E00EB9935406__INCLUDED_)
```
```cpp
void CTmDlg::OnButton1() 
{
	CTime t = CTime::GetCurrentTime();
	int nYear = t.GetYear();
	int nMonth = t.GetMonth();
	int nDay = t.GetDay();
	int nHour = t.GetHour();
	int nMin = t.GetMinute();
	int nSec = t.GetSecond();
	int nWeek = t.GetDayOfWeek();//周三
	CString str;
	str.Format("当前时间是：%d年%02d月%02d日 %02d:%02d:%02d",
		nYear,nMonth,nDay,nHour,nMin,nSec);
	//AfxMessageBox(str);
	SetWindowText(str);//SetTimer
}

void CTmDlg::OnButton2() 
{
	time_t tt = time(NULL);
	tm * pTime = localtime(&tt);
	int nYear = pTime ->tm_year+1900;
	int nMonth = pTime ->tm_mon+1;
	int nDay = pTime ->tm_mday;
	int nHour = pTime ->tm_hour;
	int nMin = pTime ->tm_min;
	int nSec = pTime ->tm_sec;
	CString str;
	str.Format("当前时间是：%d年%02d月%02d日 %02d:%02d:%02d",
		nYear,nMonth,nDay,nHour,nMin,nSec);
	//AfxMessageBox(str);
	SetWindowText(str);//SetTimer

}
```
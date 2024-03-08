[How to create toolbar from a bitmap image using CMFCToolBar](https://www.codeproject.com/Questions/80032/How-to-create-toolbar-from-a-bitmap-image-using-CM)





0.00/5 (No votes)
See more: [C++](https://www.codeproject.com/script/Answers/List.aspx?tab=active&tags=78)[MFC](https://www.codeproject.com/script/Answers/List.aspx?tab=active&tags=107)[toolbar](https://www.codeproject.com/script/Answers/List.aspx?tab=active&tags=650)[UI](https://www.codeproject.com/script/Answers/List.aspx?tab=active&tags=730)
Hello, everyone.
Here is a weird question. I would like to create an additional toolbar besides the default standard toolbar created by App Wizard. And I got a userdefinedtb.bmp (created using Toolbar Paint). Here is the code:

*** MainFrm.h ***
CMFCToolBar m_wndToolBar, m_wndFEToolBar;


*** MainFrm.cpp ***
if (!m_wndToolBar.CreateEx(this, TBSTYLE_FLAT, WS_CHILD | WS_VISIBLE | CBRS_TOP | CBRS_GRIPPER | CBRS_TOOLTIPS | CBRS_FLYBY | CBRS_SIZE_DYNAMIC) || !m_wndToolBar.LoadToolBar(theApp.m_bHiColorIcons ? IDR_MAINFRAME_256 : IDR_MAINFRAME))	
{
 TRACE0("Failed to create toolbar\n");
 return -1; // fail to create
}
if (!m_wndFEToolBar.CreateEx(this, TBSTYLE_FLAT, WS_CHILD | WS_VISIBLE | CBRS_TOP | CBRS_GRIPPER | CBRS_TOOLTIPS | CBRS_FLYBY | CBRS_SIZE_DYNAMIC, CRect(1, 1, 1, 1), IDR_TOOLBAR1) || !m_wndFEToolBar.LoadToolBar(IDR_TOOLBAR1) || !m_wndFEToolBar.LoadBitmap(IDB_FE_TB_BITMAP)) 
{
 TRACE0("Failed to create toolbar\n");
 return -1; // fail to create
}
// The code about docking
m_wndMenuBar.EnableDocking(CBRS_ALIGN_ANY);	
m_wndToolBar.EnableDocking(CBRS_ALIGN_ANY);
m_wndFEToolBar.EnableDocking(CBRS_ALIGN_ANY);
EnableDocking(CBRS_ALIGN_ANY);
DockPane(&m_wndMenuBar);
DockPane(&m_wndToolBar);
DockPane(&m_wndFEToolBar);


IDR_TOOLBAR1 is the ID of the user defined toolbar, IDB_FE_TB_BITMAP is the resource ID of userdefinedtb.bmp. And the default toolbar shows correctly, but none images in userdefinedtb.bmp are shown on the user defined toolbar. So any suggestions are appreciated. Thanks and sorry for my poor English.
Posted 9-May-10 23:44pm
[hjfyyy](https://www.codeproject.com/script/Membership/View.aspx?mid=7031640)
Updated 10-May-10 0:30am
[Moak](https://www.codeproject.com/script/Membership/View.aspx?mid=143165)
[v2](https://www.codeproject.com/script/Articles/ListVersions.aspx?aid=80032)
       
[Add a Solution](https://www.codeproject.com/questions/80032/how-to-create-toolbar-from-a-bitmap-image-using-cm#NewEntryGroup)
[Have a Question or Comment?](https://www.codeproject.com/Questions/80032/How-to-create-toolbar-from-a-bitmap-image-using-CM?cmtaid=2_80032_2#cmtAdd2_80032)
2 solutions
Top Rated[Most Recent](https://www.codeproject.com/Questions/80032/How-to-create-toolbar-from-a-bitmap-image-using-CM?tab=mostrecent)





Solution 1
Below are some additional information:
userdefinedtb.bmp'size is 32 * 16, each image's size is 16 * 16, so there are 2 images in userdefinedtb.bmp. And in the Resource View, IDR_TOOLBAR1 has 2 buttons whose size are also 16 * 16. And the button's content is drawn casually.
No one is familiar with CMFCToolBar?
  [Permalink](https://www.codeproject.com/Answers/80399/How-to-create-toolbar-from-a-bitmap-image-using-CM)   Posted 11-May-10 17:01pm
[hjfyyy](https://www.codeproject.com/script/Membership/View.aspx?mid=7031640)
[Have a Question or Comment?](https://www.codeproject.com/Questions/80032/How-to-create-toolbar-from-a-bitmap-image-using-CM?cmtaid=2_80399_1#cmtAdd2_80399)





Solution 2
C#
if (!m_wndFEToolBar.CreateEx(this, TBSTYLE_FLAT, WS_CHILD | WS_VISIBLE | CBRS_TOP | CBRS_GRIPPER | CBRS_TOOLTIPS | CBRS_FLYBY | CBRS_SIZE_DYNAMIC, CRect(1, 1, 1, 1), IDR_TOOLBAR1,IDB_FE_TB_BITMAP) || !m_wndFEToolBar.LoadToolBar(IDR_TOOLBAR1))
{
 TRACE0("Failed to create toolbar\n");
 return -1; // fail to create
}
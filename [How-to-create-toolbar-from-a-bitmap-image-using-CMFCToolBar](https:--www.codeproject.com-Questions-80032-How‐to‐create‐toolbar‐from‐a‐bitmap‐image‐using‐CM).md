```cpp
CMFCToolBar m_wndToolBar, m_wndFEToolBar;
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
```
```cpp
if (!m_wndFEToolBar.CreateEx(this, TBSTYLE_FLAT, WS_CHILD | WS_VISIBLE | CBRS_TOP | CBRS_GRIPPER | CBRS_TOOLTIPS | CBRS_FLYBY | CBRS_SIZE_DYNAMIC, CRect(1, 1, 1, 1), IDR_TOOLBAR1,IDB_FE_TB_BITMAP) || !m_wndFEToolBar.LoadToolBar(IDR_TOOLBAR1))
{
 TRACE0("Failed to create toolbar\n");
 return -1; // fail to create
}
```

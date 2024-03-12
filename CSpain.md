```cpp
BOOL CSpDlg::OnInitDialog()
{
	CDialog::OnInitDialog();
	m_sp2.SetBuddy(GetDlgItem(IDC_EDIT3));
	m_sp2.SetRange32(0,2000);
	// Set the icon for this dialog.  The framework does this automatically
	//  when the application's main window is not a dialog
	SetIcon(m_hIcon, TRUE);			// Set big icon
	SetIcon(m_hIcon, FALSE);		// Set small icon
	
	// TODO: Add extra initialization here
	
	return TRUE;  // return TRUE  unless you set the focus to a control
}
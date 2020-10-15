# Welcome to the AutoHotkey Page

<pre>
; Keyboard shortcuts Matrix
; (hash)                #      Windows logo key
; (exclamation mark)    !      ALT
; (caret)               ^      CTRL
; (plus)                +      Shift


;******************************************************************************
;			Reload/Execute this script.ahk file
;******************************************************************************
::rscript::
^!ScrollLock::			; CTRL + ALT + Scroll Lock
Run, "C:\temp\AutoHotKey\My fav AHK scripts\My fav AHK scripts.ahk"
Return


;******************************************************************************
;			Text replacements for most used keywords
;******************************************************************************
::]ty::Thank you,
Return

::]tyxx::Thank you,{enter}FirstName LastName
Return

::]yw::You're Welcome
Return

::]myph::123-456-7890
Return

::]mycell::098-765-4321
Return

::]ol::first.last@outlook.com
Return

::]hm::first.last@hotmail.com
Return

::]gm::first.last@gmail.com
Return

::]ym::first.last@yahoo.com
Return

::]myadd::
(
FirstName LastName
1234 Main St
City, State Zip
Country
123-456-7890
)


;******************************************************************************
;			Computer information
;******************************************************************************
::]myid::
SendInput %A_UserName%
Return

::]myip::
SendInput %A_IPAddress1%
Return

::]mycomp::
SendInput %A_ComputerName%
Return


;******************************************************************************
;			Dash lines
;******************************************************************************
::]-10::----------
Return

::]-20::--------------------
Return

::]-30::------------------------------
Return

::]-40::----------------------------------------
Return

::]-50::--------------------------------------------------
Return


;******************************************************************************
;			Microsoft Office AutoCorrect - Lowercase
;******************************************************************************
:C:abbout::about
:C:abotu::about
:C:abouta::about a
:C:aboutit::about it
:C:aboutthe::about the
:C:abscence::absence
:C:accesories::accessories
:C:accidant::accident
:C:accidantally::accidentally
:C:accomodate::accommodate
:C:accomodation::accommodation
:C:accordingto::according to
:C:accquire::acquire
:C:accross::across
:C:acheive::achieve
:C:acheived::achieved
:C:acheiving::achieving
:C:acn::can


;******************************************************************************
;			Microsoft Office AutoCorrect - Uppercase
;******************************************************************************
:C:Abbout::About
:C:Abotu::About
:C:Abouta::About a
:C:Aboutit::About it
:C:Aboutthe::About the
:C:Abscence::Absence
:C:Accesories::Accessories
:C:Accidant::Accident
:C:Accidantally::Accidentally
:C:Accomodate::Accommodate
:C:Accomodation::Accommodation
:C:Accordingto::According to
:C:Accquire::Acquire
:C:Accross::Across
:C:Acheive::Achieve
:C:Acheived::Achieved
:C:Acheiving::Achieving
:C:Acn::Can


;******************************************************************************
;			SQL Shortcuts
;******************************************************************************
::]sel*::SELECT`t*{enter}FROM`t{enter}WHERE`t1 = 1{enter}`tAND ROWNUM <= 10{enter}--`tAND Field_value_1 = upper('value'){enter}--`tAND upper(Field_value_2) LIKE upper('%value%');
Return


;******************************************************************************
;			Date/Time Stamps
;******************************************************************************
::]d::
FormatTime, CurrentDate,, M/d/yyyy
SendInput %CurrentDate%
Return

::]dl::
FormatTime, CurrentDate,, dddd, MMMM d, yyyy
SendInput %CurrentDate%
Return

::]dc::
FormatTime, CurrentDate,, yyyy_MM_dd
SendInput %CurrentDate%
Return

::]d1::
FormatTime, CurrentDate,, M-d-yyyy
SendInput %CurrentDate%
Return

::]d2::
FormatTime, CurrentDateTime,, d-MMM-yyyy
SendInput %CurrentDateTime%
Return

::]d3::
FormatTime, CurrentDateTime,, yyyyMMdd
SendInput %CurrentDateTime%
Return

::]d4::
FormatTime, CurrentDateTime,, MMM-d-yyyy
SendInput %CurrentDateTime%
Return

::]d5::
FormatTime, CurrentDateTime,, M.d.yyyy
SendInput %CurrentDateTime%
Return

::]d6::
FormatTime, CurrentDateTime,, MM/dd/yyyy
SendInput %CurrentDateTime%
Return

::]d7::
FormatTime, CurrentDateTime,, yyyy-MM-dd
SendInput %CurrentDateTime%
Return

::]d8::
FormatTime, CurrentDateTime,, dMMMyyyy
SendInput %CurrentDateTime%
Return

::]d9::
FormatTime, CurrentDateTime,, ddMMMyyyy
SendInput %CurrentDateTime%
Return

::]ymd::
FormatTime, CurrentDateTime,, yyyy-MM-dd
SendInput %CurrentDateTime%
Return

::]t::
FormatTime, Time,, h:mm tt
sendinput %Time%
Return

::]t1::
FormatTime, Time,, H:mm
sendinput %Time%
Return

::]dt::
FormatTime, CurrentDateTime,, M/d/yyyy h:mm tt  
SendInput %CurrentDateTime%
Return

::]dt1::
FormatTime, CurrentDateTime,, M-d-yyyy h:mm tt  
SendInput %CurrentDateTime%
Return

::]dt2::
FormatTime, CurrentDateTime,, d-MMM-yyyy H:mm
SendInput %CurrentDateTime%
Return

::]dt3::
FormatTime, CurrentDateTime,, MMM-dd-yyyyThh:mm:ss
SendInput %CurrentDateTime%
Return

::]dt4::
FormatTime, CurrentDateTime,, MMM-dd-yyyy hh:mm:ss
SendInput %CurrentDateTime%
Return

::]dtl::
FormatTime, CurrentDate,, dddd, MMMM d, yyyy h:mm tt
SendInput %CurrentDate%
Return

^!PrintScreen::		; CTRL + ALT + Print Screen
   FormatTime, xx,, dddd, MMMM d, yyyy ; This is one type of the date format
   FormatTime, zz,, h:mm tt ; This is one type of the time format
   SendInput, %xx% %zz%
Return
</pre>
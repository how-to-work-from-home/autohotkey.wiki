# Welcome to the AutoHotkey Page

<pre>
; Keyboard shortcuts Matrix
; (hash)                #      Windows logo key
; (exclamation mark)    !      ALT
; (caret)               ^      CTRL
; (plus)                +      Shift
</pre>

<pre>
;******************************************************************************
;			Reload/Execute this script.ahk file
;******************************************************************************
::rscript::
^!ScrollLock::			; CTRL + ALT + Scroll Lock
Run, "C:\temp\AutoHotKey\My fav AHK scripts\My fav AHK scripts.ahk"
Return
</pre>

<pre>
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
</pre>

<pre>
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
</pre>
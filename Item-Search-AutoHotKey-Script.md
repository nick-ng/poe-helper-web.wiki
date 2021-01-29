This is an AutoHotKey script and two functions that help you use the item search feature from the game.

The two functions convert the clipboard contents to a URL encoded string.

```ahk
#IfWinActive ahk_class POEWindowClass

; https://autohotkey.com/docs/Hotkeys.htm
; ============================
;     Change keybind here
; ! = Alt, + = Shift, ^ = Ctrl
; ============================
+^c::
clipPrev := Clipboard
Send ^{sc02E}
Sleep 250
itemContents := UriEncode(Clipboard)
Clipboard := clipPrev
Run, https://poe.pux.one/item-search?item=%itemContents%
return

UriEncode(Uri, Enc = "UTF-8")
{
  StrPutVar(Uri, Var, Enc)
  f := A_FormatInteger
  SetFormat, IntegerFast, H
  Loop
  {
    Code := NumGet(Var, A_Index - 1, "UChar")
    If (!Code)
      Break
    If (Code >= 0x30 && Code <= 0x39 ; 0-9
        || Code >= 0x41 && Code <= 0x5A ; A-Z
        || Code >= 0x61 && Code <= 0x7A) ; a-z
      Res .= Chr(Code)
    Else
      Res .= "%" . SubStr(Code + 0x100, -1)
  }
  SetFormat, IntegerFast, %f%
  Return, Res
}

StrPutVar(Str, ByRef Var, Enc = "")
{
  Len := StrPut(Str, Enc) * (Enc = "UTF-16" || Enc = "CP1200" ? 2 : 1)
  VarSetCapacity(Var, Len, 0)
  Return, StrPut(Str, &Var, Enc)
}
```
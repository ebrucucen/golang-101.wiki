VSCode... 
Right corner Analysis Tool missing, then a couple move back/forward... it is back to Go happy face... 
Error is : GOPATH entry is relative [can't install 5 tools : gopkgs, go-outline, go-symbols, guru, gorename]

---
Solution:
Menu/Preferences/Workspace Settings:

// Place your settings in this file to overwrite default and user settings.
{
    // Specifies the GOPATH to use when no environment variable is set.
    "go.gopath": "/Users/xyz/work"
}

---
20 Oct 2016: Missing tools: go-symbols, guru, gorename, gotests


---
1. Import the base module into your userChrome.css file with
```css
@import url("https://raw.githack.com/Customa/Customa-Firefox/master/Base/base.m.css");
```
2. Important any other modules you want
```css
@import url("https://raw.githack.com/Customa/Customa-Firefox/master/OtherA/module1.m.css");
@import url("https://raw.githack.com/Customa/Customa-Firefox/master/OtherB/module2.m.css");
@import url("https://raw.githack.com/Customa/Customa-Firefox/master/OtherC/module3.m.css");
```
3. Configure by changing any variables
```css
:root {
    --background: #161616;
    --foreground: #212121;
    --accent: #fa0046;
}
```
4. Open/Restart Firefox
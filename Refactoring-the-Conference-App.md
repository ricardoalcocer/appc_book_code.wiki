With the release of Appcelerator Platform 4.0, two things got broken with the Conference App.

1. The ViewPager module, which was developed by a community member, is no longer working because Appcelerator updated the Android AppCompat library.

2. Because of the AppCompat library update, the Android Styles are no longer working.

Just to be clear, these two problems were introduced by the underlying Android SDK and not Appcelerator.  They however broke the app, and to fix it, I needed to do some refactoring.

---

### ViewPager

To fix the ViewPager issue, I removed the NavidTabs module altogether, and used an Alloy Widget by Manuel Lehner called [PagingControl](http://bit.ly/1EBbJpf).  I'm not a fan of using Widgets to emulate UI, but in this case it is completely justified.  PagingControl uses a ScrollableView to create the pages (the same control we used in the iOS Version), plus adds the "PagerStrip" to the top.  The fact is that underneath, Appcelerator is using a ViewPager to implement the ScrollbleView, so the emulation is only of the actual page indicators.

### ActionBar Style

With Android L (5.0), Android now uses something called "Material Design", and with this, the ActionBar is deprecated, in favor of a control named ToolBar.  The Toolbar has minor visual differences.  For example, it no longer uses an icon on the left-hand side.  Also, the "up caret", that is, the angle bracket used to go to the previous screen, is now an Arrow.  With Appcelerator 4.0, apps built for Android use this material design.  Styling however is a bit different - and actually easier.

**NOTE: This also means that the steps detailed in the book about Android Styling using the ActionBar Style Generator are obsolete.  As you'll see in the refactored code, styling now is much easier.**

As you'll see in the resulting app, all you need to style the "Toolbar" is this:

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <style name="Theme.Alco" parent="@style/Theme.AppCompat">
      <item name="colorPrimary">@color/primary</item>
      <item name="colorAccent">@color/accent</item>
    </style>
    
    <color name="primary">#78AC80</color>
    <color name="accent">#5A7F5E</color>
</resources>
```

### Result

I created a new branch called CH6-REFACTOR, in which I modified the code for Chapter 6.  You can find it here:

[https://github.com/ricardoalcocer/appc_book_code/tree/ch6-refactor/ch6](https://github.com/ricardoalcocer/appc_book_code/tree/ch6-refactor/ch6)

As a result, the app only suffered minor visual changes as seen below:

![](http://sht.tl/D08iKw)




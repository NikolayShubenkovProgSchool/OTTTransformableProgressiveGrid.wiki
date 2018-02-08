Welcome to the OTTTransformableProgressiveGrid wiki!
How to use this view:
1. add it on storyboard or on other view and apply top, left, right constraints.

`OTTMenuView *menu = ....`

2. create views to add on gridView
this views should have non zero inartistic content size

`NSArray viewsToAdd = @[view1,view2,view3..];`

4. then call method -resetMenuViews:@[view1, view2, view3]

`[menu resetMenuViews:viewsToAdd];`

5. set progress if needed:
menu.progress = 0.5

you can change progress in animation block like this:

`[UIView animateWithDuration:2`
                          `delay:0`
         `usingSpringWithDamping:0.35`
          `initialSpringVelocity:2`
                        `options:UIViewAnimationOptionBeginFromCurrentState`
                     `animations:^{`
                         `self.menuView.progress = sender.value;`
                         `[self.view layoutIfNeeded];`
                     `} completion:nil];`
`}`

![](https://github.com/NikolayShubenkovProgSchool/OTTTransformableProgressiveGrid/blob/master/Screens/Simulator%20Screen%20Shot%20-%20iPhone%205%20-%202018-02-08%20at%2012.00.25.png)

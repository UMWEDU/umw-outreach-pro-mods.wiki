To see the WordPress block editor:

1.  Go to [https://mcurrumwwww.wpengine.com/wp-login.php](https://mcurrumwwww.wpengine.com/wp-login.php)
    
2.  Log in with the credentials for “University of Mary Washington Sandbox” in Passpack
    
3.  Go to [https://mcurrumwwww.wpengine.com/wp-admin/post-new.php?post\_type=page](https://mcurrumwwww.wpengine.com/wp-admin/post-new.php?post_type=page) (**Pages > Add New** in the admin sidebar)
    
4.  In the right sidebar, “Editor” pane, click “Switch to block editor”.
    

You will now see WordPress’s native block editor, plus the Yoast stuff stuck at the bottom. This is normal.

![](https://codeandtheory.atlassian.net/wiki/download/attachments/3515973633/Screen%20Shot%202022-07-14%20at%205.20.39%20PM.png?api=v2)

The block editor lets you combine blocks in arbitrary combinations. It’s somewhat similar to other page builders you may have seen (Elementor, Divi, Layout Builder, etc.).

The bulk of the UMW project is building custom block types for UMW editors. We are building them in two phases:

1.  First, for each block, we’re making a bare-bones interface where editors can build and save pages, with no regard for how it looks on the front end; usually the page will just be blank.
    
2.  Then later, we will update the block to look good on both front and back ends.
    

Any ticket you QA will be for one of those phases, never both. Phase 1 tickets (usually labeled “BE” or “React”) do not care about front-end appearance or matching designs, only about entering and saving data; Phase 2 tickets (labeled “FE” or “Styles”) care about all of the above.

In the screenshot above, the black plus sign lets you insert a block via a small pop-up. The blue plus sign in the upper left lets you see all available blocks, as well as Patterns, which are pre-arranged block layouts:

![](https://codeandtheory.atlassian.net/wiki/download/attachments/3515973633/Screen%20Shot%202022-07-14%20at%205.26.31%20PM.png?api=v2)

In the annotated screenshot below, I’ve inserted a Columns block, then selected the 33/33/33 starting layout:

![](https://codeandtheory.atlassian.net/wiki/download/attachments/3515973633/Screen%20Shot%202022-07-14%20at%205.27.55%20PM%20edited.png?api=v2)

The editor has automatically selected the first singular _Column_ block it placed inside the _Columns_ block. The leftmost button on the toolbar above the block lets you select the parent Columns block; the next button shows you that this is one Column block, and gives you a drag handle to move blocks around via drag-and-drop. You can also move a block over step-by-step with the arrows.

As here, many things that may seem like one block are actually nested layers of blocks. The List View button all the way to the right of the blue plus button (highlighted black in the following screenshot) will show you an outline of the entire page’s block structure:

![](https://codeandtheory.atlassian.net/wiki/download/attachments/3515973633/Screen%20Shot%202022-07-14%20at%205.44.26%20PM.png?api=v2)

Some blocks are restricted in what kinds of blocks they can go in, or that can go inside them; others aren’t. A Columns block can only contain Column blocks, and a Column can only be found inside a Columns block. But each Column can contain almost anything. Several of our block types will have such restrictions we ask you to test for.

In all cases, for every change we ask you to test, you should save the page and reload the editor; we can make and have made mistakes where some things don’t get saved properly.
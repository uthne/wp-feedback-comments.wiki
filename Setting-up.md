First you must select where on the page/post you would like to implement the question - before or after the main content, or at a custom hook. Then you select the post type it should be included on, Page, Post, etc.

You then select if the question should be included if the selected types are shown as homepage or archive.

To use the custom hook you'll have to get your favorite developer add the hook to your template at the location you want to place the question. Add this code to your template:

&lt;?php do_action('fc_feedback_hook'); ?&gt;.

If you don't have a developer laying around try using the shortcode (see Shoortcodes).  
  

![Setting up](images/setup.png)  

  
You should also Stop the Comments feed. If you don't tick this box, approved comments will show up in the sites RSS-stream.
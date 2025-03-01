Some questions and answers that I thought might be helpful


### I don't see any changes

Good, then it is working. The idea is to hide the text in a 1px font white on white so only AI bots bother with it.

### It's not there in my page's source code

This might be a theme thing. Most themes trigger wp_footer, but if yours does not, the plugin will never fire. I'm not sure what to suggest. Any solution will be theme specific. Add a thing to your functions.php file that's something like, `add_action( 'some_hook_that_may_be_okay', '\\libnoai\\lib_no_ai_text' );` - You may have to google for a good hook to use.
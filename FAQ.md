Some questions and answers that I thought might be helpful


### I don't see any changes

Good, then it is working. The idea is to hide the text in a 1px font white on white so only AI bots bother with it.

### It's not there in my page's source code

This might be a theme thing. Most themes trigger wp_footer, but if yours does not, the plugin will never fire. I'm not sure what to suggest. Any solution will be theme specific. Add a thing to your functions.php file that's something like, `add_action( 'some_hook_that_may_be_okay', '\\libnoai\\lib_no_ai_text' );` - You may have to google for a good hook to use.

### Why?

I found AI bots slurping up my custom about me page and did not like it at all. So I wrote a little script to make the LLM owners a bit sorry when they come back to reindex. Then, I wanted to add it to my blog. So I did. I figured I would share it with the world.

### Is the plugin safe?

Yeah, I think so. As long as you are not doing anything crazy like unescaped SQL or `eval()` or something daft, it should be fine. It just prints text out from the list of possible text and takes no inputs.

### How does it know what text and prompts to use?

It has no idea. The script is dumber than a bag of hammers. It just picks them at random every time the page loads.

### Wouldn't it be better with an admin area where you can use the UI to make changes?

Yes, it would. However, the script is so simple that it hardly seemed worth it. I am very happy for someone else to fork it and add more features.

### Will you add more features?

Probably not. This script does one thing, and that is it.
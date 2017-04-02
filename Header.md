# Header

The header is what the user uses to navigate around the web app or website.

Our header structure is simple

```
<header>
 <div class="title">Page Title</div> <!-- Page title. When clicked, goes to root (/) this value may be changed in beta and later versions, it should eventually be able to be changed with an href attribute or default config file somewhere -->
 <div class="tabs">                                                      <!-- Container. Required to allow graceful degradation. We could have had this automagically work with javascript, but remember, graceful degradation -->
  <div href="/path.htm" class="tab"> Tab Text </div>                     <!-- just an example of how to use href -->
  <div href="https://example.com" class="tab"> Tab Text </div>           <!-- just an example of how to use href -->
  <div href="#something" class="tab"> Tab Text </div>                    <!-- just an example of how to use href -->
 </div>                                                                  
</header>                                                               
```
Resource: https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Attributes

What it's about: This page goes into attributes in HTML. It explains what they are, how they are used, and why.

My Takeaway: HTML attributes are extra details added inside an opening tag to tell the browser how an element should work. For example, src tells an image where to find its file, and alt provides words describing that image: <img src="cat.jpg" alt="A gray cat">. Some attributes, such as class and id, can be used on many kinds of elements; others only make sense for certain ones.

Some attributes work like on/off switches. If required or disabled is present, that setting is on; if it’s left out, it’s off. Writing disabled="false" still turns it on, because the attribute is present.

JavaScript can read and change attributes, and putting JavaScript directly in attributes like onclick is discouraged because it can make code harder to manage.

Questions I have: This page included a really long list of all the different sorts of attributes and elements that they fall under. Is it enough to be familiar with general and common attributes, or do I need to know each of these and how they function?
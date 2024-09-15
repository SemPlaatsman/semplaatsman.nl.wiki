# Challenges and Lessons Learned

Throughout the development of semplaatsman.nl, various challenges provided valuable learning experiences. This page outlines some of the key obstacles faced and the lessons taken away from them.

## Challenge 1: MDX Integration Attempt

**Challenge:** Initially, I attempted to use MDX for managing project content, aiming for a flexible and easy-to-update system with easy external integrations. However this required a large amount of bad practices and monkey patching. For more information, see how I tried [integrating an MDX-powered projects approach](https://github.com/SemPlaatsman/semplaatsman.nl/commit/21bfa81796a7a4d8cce8cd95dcfa2aa8c307e336). 

**Lesson Learned:** While MDX offers powerful capabilities, it can introduce complexity in certain environments, especially with static hosting. The importance of evaluating technology choices not just for their features, but also for their compatibility with the entire project stack provided a valuable lesson.

**Solution:** I transitioned to a more straightforward React component-based approach with data objects. This solution maintained flexibility while reducing complexity and improving performance.

## Challenge 2: Responsive Typography

**Challenge:** Implementing a responsive typography system that maintained consistency across different viewport sizes proved challenging, especially when trying to change SCSS variables based on viewport size. In the original CSS code from [codewithsadee/vcard-personal-portfolio](https://github.com/codewithsadee/vcard-personal-portfolio), the value of the CSS variables was changed based on the viewport size, this was unfortunately not possible or very hard to do in SCSS. 

**Lesson Learned:** Sometimes, sticking to the basics can be more effective than forcing a particular approach. The value of stepping back and re-evaluating an approach when faced with technical limitations was learned.

**Solution:** A tiered font size system was developed, creating a set of standardized sizes that could be applied across different viewports. This allowed overall consistency while adapting to different screen sizes.

## Challenge 3: Email Service Integration

**Challenge:** Setting up an email system that was secure, functional, and compatible with a static hosting setup proved to be complex. A lot of issues arose with email address obfuscation, email marking, and service compatibility.

**Lesson Learned:** Integration of third-party services often requires patience and multiple iterations. I learned the importance of thoroughly testing each solution and being willing to pivot when a chosen path proves problematic.

**Solution:** After trying several services (Gmail, SMTP2GO, Mailjet), I eventually settled on a combination of EmailJS and Mailgun. This setup provided the right balance of functionality and compatibility with a static hosting environment. 

## Overall Lessons

1. **Simplicity is key:** Sometimes, simpler solutions (like the component-based projects approach) can be more effective than more complex ones (like the MDX setup).
2. **Adaptability is crucial:** Being willing to change course when faced with obstacles led to better solutions.
3. **Thorough testing is essential:** Especially when integrating third-party services, comprehensive testing can reveal issues that aren't immediately apparent.
4. **Understanding the entire stack matters:** Choices made for one part of the project can have significant impacts on other areas.

These challenges and lessons have not only shaped the current version of semplaatsman.nl but will also inform future development decisions and contribute to my growth as a developer.
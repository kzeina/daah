---
permalink: /Assignment-3/
title: "Assignment-3"
---

This page is for my third assignment in Intro to DH.

# Corpus Building

We initially planned to build a corpus from images of the old souk in Tripoli, Lebanon, but after some browsing we realized that there wasn’t enough visual variety in the photos for them to be categorized into four groups. We then decided to build a corpus from the Spider-Man comics by simply searching “Spider-Man comic book covers” and then downloading them via the Image Downloader Chrome extension. We curated an initial corpus of around 40 images before we started getting repeated covers in the search results, so we decided to test these out first using DV Explorer to see how its models interpret the images. After running the images through DV Explorer’s image caption, object detection, and zero-shot model, we realized that while the model is capable of identifying them as "cartoons," it wasn't really able to identify the characters as Spider-Man and such, indicating that the model could not read the text within the image as it is not multimodal. We then decided to expand the corpus by including posters of both the live-action and animated Spider-Man movies as well as key graphics from Insomniac’s Spider-Man video games for Playstation; the finalized corpus contains 97 images across these four types. 

# Part 2: Orange Data Mining
For the first clustering exercise, we decided to try clustering with the SqueezeNet and Inception v3 models, as these two models are the most lightweight but still have considerable differences in strengths. According to Gemini, Inception v3 is more capable of capturing details accurately, so we expected the model to perform better in clustering the images according to style.

![image-1](/daah/assets/images/image-1.png)
*Image plot generated with SqueezeNet*

SqueezeNet’s hierarchical clustering is not as straightforward as expected. There seems to be a subtle progression from left to right, from comic/cartoonish images to live action posters, but in general the model is not able to distinguish between the distinct visual styles of the Spider-Man comic covers, live action movie posters, and animated movie posters. We then picked 3 of the model’s hierarchical clusters to try to identify general patterns and trends in the clustering:

![image-2](/daah/assets/images/image-2.png)
![image-3](/daah/assets/images/image-3.png)
![image-4](/daah/assets/images/image-4.png)

We think that SqueezeNet’s hierarchical clusters show a tendency to group images according to the overall color schemes: 1) illustrated posters and covers featuring highly saturated yellow, red, orange 2) a mix of comic covers and live action and animation posters featuring orange, dark blue, pops of red 3) theatrical posters dominated by either grayish blue or dark orange with splashes of dark red. However, we’re not exactly sure why the dark oranges and grayish clues were clustered together in the third group. In Chapter 3 of Distant Viewing: Computational Exploration of Digital Images, Taylor Arnold and Lauren Tilton mention that orange is the most common dominant hue in character-focused movie posters as human skin tones are registered as orange by computational algorithms. However, we feel like this doesn’t necessarily apply to our corpus as Spider-Man is masked in his red spandex in the majority of these posters, so there must be something else other than dominant hue alone that allows the model to recognize them as commercial movie posters. There is the possibility that instead of clustering the images according to dominant hue alone, the model is also identifying the presence of Spider-Man’s darker, distinct silhouettes against flatter backgrounds among these posters. 

![image-5](/daah/assets/images/image-5.png)
*Image plot generated with Inception v3*


In contrast, Inception v3 seems to be able to distinguish between mediums. Towards the right side are vintage comic covers, and towards the left side are movie posters. The pattern along the vertical axis is not as observable, but we noticed that the images near the top more prominently feature Spider-Man’s mask up close, while the ones near the bottom do feature the mask but alongside multiple other characters in more crowded compositions.

![image-6](/daah/assets/images/image-6.png)
![image-7](/daah/assets/images/image-7.png)
![image-8](/daah/assets/images/image-8.png)

Inception v3’s hierarchical clustering further demonstrates its ability to identify stylistic similarities. For example, it correctly clusters the following groups:
- covers from the Silver and Bronze Age of comics (from 1956-1970 and 1970-1985, respectively), featuring thick ink lines and flat colors
- posters of the early 2000s Spider-Man trilogy directed by Sam Raimi, which are dominated by highly saturated red-and-orange gradients
- posters of the animated Spider-Verse movies, which predominantly feature purple and orange in the compositions in addition to centering a different Spider-Man with a black and red suit
We believe Inception v3’s ability to group the Silver and Bronze Age comic book covers together can also be attributed to the presence of text titles, which the model likely registered as a recurring visual motif. Overall, Inception v3 still seems to be clustering images according to dominant colors but with higher precision than SqueezeNet in terms of recognizing recurring patterns and textures.

# Part 3: Orange Data Mining (Categorized)
For the supervised clustering exercise, we decided to continue with the Inception v3 model as its previous performance in clustering according to visual style aligned better with our expectations. We organized our corpus into four categories:  
- Pose: images that feature a centered spiderman in a dynamic pose
- Action: images that depict spiderman in combat with at least one other character
- Close-up: images that feature close-ups of spiderman’s face (masked or unmasked)
- Floating heads: images (mostly movie posters) that predominantly feature the busts/heads of multiple characters at once, colloquially referred to as “floating head posters” online as criticism of the uninspired composition
While categorizing the images, we found it difficult to distinguish between “pose” and “action,” as the latter category naturally entails dramatic poses. We had to narrow the scope of “poses” to images that predominantly featured Spider-Man in a dramatic pose against plainer backgrounds, and “action” to images that featured Spider-Man in combat against at least one other character.

![image-9](/daah/assets/images/image-9.png)

Inception v3 performed best in predicting the “pose” category but struggled with “action,” which was unsurprising considering we also noticed an overlap between the two categories while categorizing the images. 6 out of 15 images in “floating heads” were mistaken for “pose,” which is likely due to the fact that these posters often include a smaller Spider-Man posing in front of the main portraits, as seen below. 

![image-10](/daah/assets/images/image-10.png)

# Part Four: 2DCLIP

![image-11](/daah/assets/images/image-11.png)

After the previous clustering exercises, we were curious about what models recognize as “action.” We uploaded the uncategorized corpus onto 2DCLIP and set the x-axis as “comic” and y-axis as “action.” As expected of a multimodal model, 2DCLIP was able to cluster the comic covers on towards the right, likely recognizing the flatter colors and thicker ink lines along with the boxes of text, and movie posters towards the left. Interestingly, the model found the live action and animated movie posters to be more “action”-packed than comic covers that explicitly depict Spider-Man in combat against other characters. We decided to change the y-axis from “action” to “combat” for specificity; the overall trend remained roughly the same, although a comic cover depicting the Punisher wielding a gun was placed above everything else for “combat.” This suggests that the model associates “combat” with the presence of firearms over dynamic poses and sci-fi elements. 

![image-12](/daah/assets/images/image-12.png)

# Part Five: Discussion

While both SqueezeNet and Inception v3 mostly cluster images according to dominant colors, Inception v3 is able to pick up on recurring visual elements such as character poses and blocks of title texts that then guide its groupings. The hierarchical clustering by Inception v3 demonstrates this ability to distinguish between art styles, but the model then struggled to accurately predict our categories, which we organized based on compositional choices. Much like the Monet/Manet comparison we looked at in class, these algorithms do not have a grasp on concepts of authorship but instead rely on intuitive visual elements such as color distributions and recurring patterns to guide their clustering. This is evidently not always the best approach to distant viewing comic art, as the medium is known from creative uses of ink color that can sometimes confuse algorithms. If we were to train an algorithm to look at comic materials specifically, working with a multimodal model that looks at both the visual and textual components would likely improve the accuracy of the clustering as comics are a very text-based visual medium. The model would need to be taught to recognize titles, issue numbers, and creator names as textual elements separate from art style; It would also need to be taught how to recognize poses from shapes so that it can distinguish between static, rigid stances and more dynamic poses.
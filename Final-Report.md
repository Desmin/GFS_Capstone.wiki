Prepared by: Desmin Little, Wesley Guthrie

[Final Presentation](https://docs.google.com/presentation/d/1dwh-QIIhiaVPWJQbgyH6tS4hlhd2-tsp0B4PlmMeJXA/edit?usp=sharing)

# Abstract
Gordon Food Service provides a recipe management software to its consumers. The process of adding recipes to this manager can be improved with a recipe interpreter. A recipe interpreter would allow a consumer to upload images of their recipes, where they would automatically be imported into the manager. To solve this problem, we used Optical Character Recognition (OCR) to extract text from an image and lexical analysis to identify a recipe’s components. This method proved mostly unsuccessful, but we found that a better solution would involve machine learning. Specifically, we recommend natural language processing, as training and using an AI model would provide better accuracy and stability.

# Introduction
The Gordon Food Service’s (GFS) recipe manager is supposed to aid a consumer of, for example, a restaurant manage recipes they make in bulk. The manager allows the consumers to build their recipes within, where it will break down the cost of the recipe into individual portions. From this point, a consumer can order the ingredients they need from within the manager. According to GFS, creating and managing recipes within the manager has several similar steps for each component of a recipe, creating a tedious and difficult user experience. This becomes especially apparent while inputting individual ingredients. GFS has their own database of all available ingredients that they sell to a consumer. Searching through, finding, and selecting the correct ingredient can be difficult, especially if the consumer uses any specialty ingredients.

![Project Outline](https://image.ibb.co/kzLtjH/project_outline.png)

_Figure 1: Project Outline_

The figure above (Figure 1) shows the proposed solution to this problem, but simplifying the process of creating a new recipe proved to be quite a task. The idea is simple: allow a consumer to take an image of the recipe they want added to the manager, and a technological solution will interpret the recipe, input it into the manager, and allow the consumer to review the changes. Our solution involves machine learning and lexical analysis. Machine learning, specifically Optical Character Recognition (OCR), is used to extract text from an image, while lexical analysis is used to interpret the components of a recipe from some given text.

# Recipe Interpreter

## Optical Character Recognition (OCR)
The first hurtle we had to get over was extracting text from an image. The basis of this project was to take an image of a recipe and interpret the components of that recipe. To be able to do this, we needed to find a solution that allowed a computer to extract text from an image, but we preferred not to over-complicate the solution. Machine learning was the best choice, because computer vision is the easiest and most widely used method of extracting text from an image. Our goal was to find an open source OCR implementation that would allow us to do just that.

One of our earlier group members suggested an OCR implementation created and maintained by Google. He spoke highly of it and had planned on taking on the role of implementing our use of the engine. Unfortunately, when he unexpectedly dropped out of the course, we were forced to do that part ourselves. This was not too large a setback, but we think that if we had been given the opportunity to research this engine more before using it, our outcome would have differed.

### Tesseract
The Tesseract is a Google open-source machine learning project that has been under development for years. It does a great job of extracting text from simple and clean high-quality images of text. This is a direct result of the type of training the current version underwent. Google provides all the resources to train the Tesseract on a new model, an overall better option, but it was not a plausible option given the time we had to complete this project. With these findings, we decided to use the Tesseract as-is. This decision caused us quite a lot of trouble, specifically related to accuracy of the engine when trying to extract text from an image of a recipe.

### Accuracy
Accuracy was the biggest issue we experienced throughout the project. We spent a lot of time trying to figure out the best solution to this issue, spanning several sprints before the solution worked well enough to make progress on anything else. The issue came to light very quickly. Once we had the user interface up and running, we started testing the OCR engine. Figure 2 is a wonderful example how well the Tesseract is able to extract text from an image of a recipe. As you can see, the engine is not able to identify much.

![Accuracy](https://image.ibb.co/jmUwJc/accuracy_example.png)

_Figure 2: Tesseract's Accuracy_

After some research, we found that this issue is directly related to how the Tesseract tries to find individual characters and the sentences that contain those characters. Figure 3 gives you a good example of how image quality and orientation can mess up how the OCR engine identifies lines and characters.

![Line Identification](https://raw.githubusercontent.com/wiki/tesseract-ocr/tesseract/skew-linedetection.png)

_Figure 3: Tesseract's Line Identification_

To solve this issue, we decided to force a specific format. All recipes have a single column format, with the title on top, followed by the ingredients and finally the directions. We chose this route to allow us to focus on implementing the interpretation. It also gave us insight into how GFS would have to go about implementing their own OCR engine if they were to get any useful accuracy.

![Good Accuracy](https://image.ibb.co/mncoWx/good_accuracy.png)

_Figure 4: Decent Accuracy_

The figure above shows how improved the accuracy became once we implemented the strict formatting. Even then, though, we still ran into issues. At this point, we are not sure what else could be done to improve the accuracy further other than to train our own model for use in the Tesseract.

### Tess4j
In order to make calls to Tesseract programmatically we utilized a library called Tess4j. Tess4j is a wrapper for Java that allows the user to make API calls to Tesseract, rather than using the command line to run Tesseract. Tess4j also allows the user easily make changes to the options that we feed to Tesseract when performing OCR.

## Image Preprocessing
One of the major changes that helped to improve the accuracy of the Tesseract was image preprocessing. The quality and format of an image greatly affects how well the OCR engine is able to extract information. After some research, we decided to implement a select few of the recommended preprocessing techniques. That implementation proved useful.

### Research
The GitHub wiki for the Tesseract contains a page about improving accuracy. It recommends rescaling, binarisation, noise removal, deskewing the image, and border removal. The page also lists recommended libraries that can be used to implement these processing measures. After looking into javaCV's libraries, we decided to use Catalano, because that library was written purely in Java. This made integration into our application fairly easy. Catalano API call were easier to understand and more straightforward to implement.

### Implementation

    public String preprocessImage(String pathToImage) {
        System.out.println(pathToImage);
        FastBitmap image = new FastBitmap(pathToImage);

        Grayscale grayscale = new Grayscale();
        Resize resize = new Resize((int) (image.getWidth() * 1.5), (int) (image.getHeight() * 1.5), Resize.Algorithm.BILINEAR);
        BradleyLocalThreshold bradleyLocalThreshold = new BradleyLocalThreshold();

        grayscale.applyInPlace(image);
        resize.applyInPlace(image);
        bradleyLocalThreshold.applyInPlace(image);

        String pathToFile = System.getProperty("java.io.tmpdir") + "tmp.png";
        System.out.println(pathToFile);

        image.saveAsPNG(pathToFile);

        return pathToFile;
    }

Above is our preprocessing implementation. We decided to implement grayscaling (binarisation), resizing, and bradley local thresholding. Bradley thresholding aided in noise removal and sharpened text in the image by changing contrast and brightness settings. The figure below shows the resulting image after preprocessing has occurred.

![Image Preprocessing](https://image.ibb.co/idMUMx/preprocessing.png)

_Figure 5: Image Preprocessing_

## Recipe Interpretation
A major part of this project is the interpretation of the recipe text we get from Tesseract after it performs OCR. In order to create the XML or Java objects that are to be inserted into the Recipe Manager database, the recipe text must be interpreted and separated into its title, ingredients and directions. 

### Research
While deciding how to interpret the recipes we researched two methods: natural language processing (NLP) and lexical analysis. NLP is an area of artificial intelligence that utilizes statistical inference algorithms. 

NLP would require choosing algorithms for a model, changing the weights involved in the algorithms, training the model with huge amounts of data (in the form of recipe text), testing the model, and repeating this process until we find that we are satisfied with outcome. This can take large amounts of time, longer than the 15 weeks we had for this project. As undergraduate students it was determined that adding and sort of artificial intelligence element to the project was out of scope. This left us with lexical analysis. 

Essentially this means picking a recipe format and breaking it down into a set of rules. These rules are followed exactly without any variation. If the recipe text deviates from the format at all and this change is unaccounted for in the rules then the results will have errors. These rules need to be continually updated when a new recipe format is chosen, however, they are easy to write and update. Because this is the only other option we could see, we ended up choosing to interpret the recipes using lexical analysis.

### Lexical Analysis
Lexical analysis works by separating the file into lines, then separating the lines into tokens. Based on the general structure of a recipe format we are able to assume where certain key bits of information (such as the title of the recipe, or the amount of an ingredient) will be in the recipe text. In order to write the rules to do this a recipe format must be analyzed to find patterns, then those patterns must be translated into rules. For instance, a format may force the ingredients to be in the following format: amount, metric, ingredient or 4 cups water.

## User Interface

![User Interface](https://image.ibb.co/dNnrJc/user_interface.png)

_Figure 6: The UI, showing the main and options stage._

Our original project proposal called for the use of a web application, but due to changes in team size we shifted to a desktop application. We made that decision, in part, to make the project more manageable. We used JavaFX, mostly because the API allows for easy separation of application logic and the view. This was desirable because GFS wanted to easily be able to port our logic to a web application if they were to use it as a base in the future. JavaFX also provides a scene builder, shown in the figure below. This made creation and management of the user interface very simple. We were able to preview changes without having to run the main application.

![JavaFX's Scene Builder](https://image.ibb.co/eW9Vdc/scene_builder.png)

_Figure 7: The Scene Builder_

### Implementation
As was said before, JavaFX allows you to easily separate the application's logic from it's view. It achieves this through injection. The user interface elements are built using FXML documents that make a reference to a controller class, shown below.

![FXML & Controller](https://image.ibb.co/cPcSPH/fxml_controller.png)

_Figure 8: Visual of the Connection between a FMXL document and its Controller_

The JavaFX API connects these documents behind the scenes, so the controller class, which contains all the logic, can be taken and used elsewhere without ripping it out of user interface elements. We implemented a FXML document for the main and options stage (window) as well as their respective controllers. Running the application is done separately from the controller classes, so they are genuinely separate from the view while still being essential for the view to function.

## Areas of Technical Growth
**Desmin**

I had very little experience working with OCR technology nor had I any experience working with image processing APIs. Throughout this semester, I was exposed to both of these topics in depth. I had to learn how, in a high overview, the Tesseract performs its OCR operations and how I'd be able to improve the overall accuracy of those operations. In relation to that accuracy, I learned how to perform image processing and how certain image processing techniques work on an image. I had prior experience using JavaFX before this semester, but I was able to delve deeper into how the API works and how to properly build and maintain a UI built with that framework.

Writing the sprint reports and giving oral presentations were both beneficial to me. I had very little experience writing technical reports, especially those related to a project I'd been working on. I feel more prepared to write such a document if it were required. I've never been great and giving presentations, but I feel that being required to present every couple of weeks had helped me. I feel more prepared to give future presentations and I generally feel more comfortable with the idea.

I also found our unique situation to be helpful for my development. There being only two of us, we had to communication more effectively and divide the work up well enough to make sure everything gone done in a timely manner. It took a decent amount of planning and coordination to get to where we are with the project. I feel that I've grown because of this experience. 

**Wesley**

Before this project I had never worked with OCR or NLP. I needed research the topics efficiently to make sure I understood the concepts, how to implement them, and what resources were available. I firmly believe that being able to effectively research unfamiliar topics is an important skill for a computer scientist to have, and this reinforced my researching abilities. Having only so much time to spend on both researching the topic on my own and write the code for the project simulated a work environment where I am working on a new technology, and I believe I am better off for having worked on these new technologies because of this.

My only exposure to writing technical reports has been in school, and these assignments until this point have been very structured and not open ended. Although the information required from us in this class was laid out it varied between groups. This made it feel much more open ended and therefore required me to do a lot of critical thinking when putting together reports, presentations and the final poster. Although I was confident in my ability explain my code and concepts through speech, I am now much more confident in my ability to explain my work through text and presentations.

I have worked with several different languages before and their available libraries, but before this project I had never had to find and download a Jar file to use a library (like we had to do with Tess4j). This was an incredibly valuable experience for me. With so many different libraries written by other people that are vastly helpful I should not be limited to using Maven or Gradle to use the code that others have made available for use. I believe this skill will translate to other languages as not every language has convenient package managers like Maven and Gradle. 

# Software Engineering Code of Ethics and Professional Practice

_1.01. Accept full responsibility for their own work._

Work is acknowledged and logged by git commits and personal journals. 

_2.01. Provide service in their areas of competence, being honest and forthright about any limitations of their experience and education._

Work was split up to better suit the person implementing a feature. For example, Desmin had prior experience with JavaFX, so he took on most of the work creating and implementing the user interface. Help was provided by the other team member when it was needed, though.

_3.02. Ensure proper and achievable goals and objectives for any project on which they work or propose._

Our goals changed often to support where we were at in the project and where we wanted to end up. We kept a simple set of goals static, but changed how we would achieve those goals based on the current conditions.

_3.05. Ensure an appropriate method is used for any project on which they work or propose to work._

Before each phase the project was executed we spoke with professors and did research to ensure we were choosing the correct path to take.

_4.03. Maintain professional objectivity with respect to any software or related documents they are asked to evaluate._

When evaluating each other's code we made sure stay professional and point out any flaws. 

_7.03. Credit fully the work of others and refrain from taking undue credit._

Any resources and libraries we used were adequately mentioned and thanked. For group members, git commits and journals helped to ensure due credit was given.

_7.04. Review the work of others in an objective, candid, and properly-documented way._

In addition to peer evaluations, our git repo required that any merges to the master branch were reviewed by another person. This ensured that all work was reviewed in a wholesome way.

_8.02. Improve their ability to create safe, reliable, and useful quality software at reasonable cost and within a reasonable time._

This entire project was treated with professionalism and as a learning experience. We did our best to write high quality code and improve our abilities to write enterprise level programs.

# Teamwork Reflection
In order for this project be a success teamwork was an absolute necessity. With only two of us working on it any failure by either of us to hold up our end of the project would result in half of the project being unfinished. Both of us put forth our best effort. We were able to find time in our schedules to meet to plan the project, help each other when met with blocking code or conceptual issues, and work on class related work (presentations and posters).

# Conclusion
This was a difficult and interesting learning experience for both of us. Although it was difficult, we found a way to continue the project with only two group members as opposed to the four we started with. Gordon Food Service was kind enough to supply us with an intriguing problem, interpreting images of recipes to add to their recipe manager database.

We both had to research topics (optical character recognition, natural language processing, and lexical analysis) in order figure out how we finish this project. We settled on using Tesseract for the OCR and implemented it using Tess4j. We decided that lexical analysis was the logical route to take when it came to the recipe interpretation.

The project ended being a solid proof of concept for a recipe interpreter. The goals that we set out to complete have either been met, or explanations for why they were not met have been given with suggestions for how to approach them in the future. The OCR needs to be improved, as well as the pre-processing of images that are fed to Tesseract, and NLP needs to replace lexical analysis in order for the recipe interpreter to be future-proof. 

# Future Work
Future work would need to be focused on two distinct areas. Improving the optical character recognition (OCR) and training a model for natural language processing. 

Currently the OCR Tesseract provides is good, but even with a large amount of pre-processing there are errors in the recipe text after the OCR. This causes errors in the lexical analysis and makes it much more difficult to know if the rules for the recipe format are working correctly. This can be fixed either by creating a new OCR engine specifically for recipe analysis (although this would be an immense amount of work), or by perfecting the pre-processing done before the OCR. Although we have done a large amount of research and implemented several pre-processing methods, there must be more methods that can be utilized that could work better. It is just a matter of trying different ideas and seeing if they happen to work.

The next step for creating a reliable recipe interpreter is not adding more formats to the lexical analysis process. This would require a team to continually research new formats and add them to the list of approved recipe formats. Instead a natural language processing model would need to be created, trained and tested. Although this be an investment, it would be a long-term solution for the issue of interpreting recipe text. It would also be more reliable and a well trained model would not only work for its test data, but be able to work predicatively with recipe formats that it has not before been exposed to.
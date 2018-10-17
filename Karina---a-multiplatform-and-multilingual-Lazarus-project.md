The project is created and developed with the Lazarus IDE. 

# Quickstart
If you find a compiled version for your system in the directory bin, you can download and use it. If there is no version working on your system, you can try to get a Lazarus IDE version for your system from [lazarus-ide.org](https://lazarus-ide.org) or another website that offers something compatible, then open the project karina.lpi and build (compile) it for your system. After that was successfully, you make or update the content of the bin directory for your system by executing make from the projects main directory like described in the section Make binaries.

# Contibuting

For the basics, please read the file CONTRIBUTING.txt. It describes the best known procedure to contribute to this project. All other ways would require that I work more (longer) for not more effect. If it is usefully to you, you can be listed as co-worker or author of your work in the project documentation, for example your name and Website or e-mail address.

## Contributing changes or extensions to the code
To start the collaboration execute, what is described in the file CONTRIBUTING.txt!

Then you should get and install the Lazarus IDE with all tools it is depending on. After that you can edit the code or add your new code by using the Lazarus IDE. Your changes should not lead to that the project cannot be compiled. If you have reached that state and are satisfied with your work, push it to your fork an github, then send me a pull request!

## Contributing to a translation of the UI to a language.
By experience, best translations are such of a human, that translates from a foreign language, he knows good, to his own language (mother tongue). It is also necessary, that the translator knows, how to run a program on a computer and how this special program is used. 
The initial UI language and thus the default language of this project is German. Nevertheless, it should be no problem to translate it for somebody who understands English, because the English translation will be the first, that is updated, when something has changed in the original Language. It is also good to use the English translation, if there are passages you cannot or don't want to translate because you are in doubt, whether you would do it good enough. In that case, the English text will be displayed for an untranslated passage. A user might understand it better than a bad translation, and it offers the chance, that another contributor can provide a good translation to your language. The only file that has to be edited is the .xy.po file for the target language. If there is no file locale/*.xy.po with xy as the shortcut for your language, tell me, and I will create it for you together with an Item in the Language menu of the app, so that you can test, whether your work will be OK. The recommended tool to translate a .po file is poedit. It exists for several systems. For some systems exist other compatible editors. Because a .po file is a UTF-8 text file, you could also edit it with karina or another UTF-8 text editor.


The prototype UI was made in German, because it started as a learning project for German beginners. Nevertheless, there is a translation to English, that can be selected via a main menu item containing an usual icon for every available language. If you don't understand German but want to provide a translation to your language, you can copy the file locale/karina.en.po to locale/karina.xy.po and edit locale/karina.xy.po. In that case you have to replace the English texts with text in your language xy.



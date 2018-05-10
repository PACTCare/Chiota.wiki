You can now integrate your own Microsoft Bot Framework Chatbot into Chiota. Therefore, you simply need to set up a direct line Channel API 3.0. You can read more about it in the official [Microsoft Bot Framework documentation](https://docs.microsoft.com/en-us/azure/bot-service/rest-api/bot-framework-rest-direct-line-3-0-concepts?view=azure-bot-service-3.0). 
<img src="https://chiota.blob.core.windows.net/screenshots/directline.PNG" width="700" />

Once you have created your direct line API 3.0, you can replace the following code: 

https://github.com/Noc2/Chiota/blob/master/Chiota/Chiota/ViewModels/ContactViewModel.cs#L35-L43

And that’s it! 

If you need any help setting up Chiota or you want to integrate your bot in a compiled Chiota version. Feel free to contact me on [LinkedIn](https://www.linkedin.com/in/david-hawig-206a44b1/) or via mail (david.hawig[at]florence[dot]chat).

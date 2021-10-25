### Introduction

Since [cb824c2](https://github.com/userbotindo/Anjani/commit/cb824c2d1d9e35bb1462aab2d6c01dd5cf3536bd) Anjani introduce a Spam prediction plugin using machine learning. At first the prediction process is handled by our private REST API. Then from [e5d853df](https://github.com/userbotindo/Anjani/commit/e5d853dfbdc805459601d453b2aabb084a8004b9) the spam prediction is applied Natively to the bot as the bot chats grow bigger (Handling many message updates).

Spam predictions are simply made as many groups needed protection from people sending spam messages. The bot will protect the group from spam immediately when it detect a spam message. It will automatically delete the message that have a high probability for being a spam message. 

***

### Spam Predicting

**Is the spam prediction reliable?** Well.... sometimes yes and sometimes no. A false positive is unavoidable in the spam prediction. But, no worries because you won't get banned just by your message being detected as spam. Every detected message will be logged on [SpamPredictionLog](https://t.me/SpamPredictionLog). You can cast a vote there to determine whether the text is a spam or not to help improving the Spam Prediction Model.

***

### FAQs

**How can I use the Spam prediction on my fork?**

Spam Prediction is an **exclusive** plugin for [Anjani](https://github.com/userbotindo/Anjani). Any fork from this repo won't benefit any of spam prediction. The bot will still running well even if it doesn't have this plugin. You might see ` INFO      |  bot          |  Unloading plugin 'SpamPredict' (SpamPrediction) from 'anjani/plugins/spam_prediction.py'` on the log output. You can just ignore it, those log won't affect other plugins. We *might publish our REST API for the spam prediction in the future but we can't give any certainty about this.

**I want to make my own Spam Prediction**

Go ahead, if you want to make your own model that is compatible with our code you can use [Scikit-learn](https://scikit-learn.org/stable/). Wrap your estimator on the [`sklearn.pipeline.Pipeline`](https://scikit-learn.org/stable/modules/generated/sklearn.pipeline.Pipeline.html), Load it to the [`anjani.plugins.SpamPrediction.model`](https://github.com/userbotindo/Anjani/blob/0817049f3762244fa111e2c8353ed8269d1f3414/anjani/plugins/spam_prediction.py#L57) and it should ready to go. You can are free to use the message logs on [SpamPredictionLog](https://t.me/SpamPredictionLog) to train your model.


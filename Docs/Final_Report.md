i. **Which insights did you gain from your EDA?** 

This was a very large dataset with over 6 million rows. There were no missing or duplicate values found. There were only approx 8,100 cases of fraudulent transactions, making up less than 1% of the total amount of transactions. Because of how uneven the split was, and how rare fraud actually is, it was irrelevant and essentially pointless to focus on accuracy for evaluation. Precision, Recall and overall F1 scores were much stronger and relevant metrics to evaluate how well the Model fit and predicted fraud.

There was a noticeable pattern early on regarding fraudulent data types, with only 'TRANSFER' and 'CASH_OUT' being flagged and marked for fraud. There was also multicollinearity discovered within the Correlation Heatmap, specifically with 'oldbalanceOrg' and 'newbalanceOrg', and 'oldbalanceDest' and 'newbalanceDest'. They both had a near perfect correlation of 1.00.
Honing in on the orange plot points of the scatter plot, it was evident that the fraudulent transactions drained origin accounts to zero, mirroring the earlier EDA.

ii. **How did you determine which columns to drop or keep?If your EDA informed this process, explain which insights you used to determine which columns were not needed.**

Based on the earlier EDA, I had to weigh my choices carefully. Part of this assignment was to keep 'noisy datasets' as a background topic; a topic discussion in regards to datasets like fraud, where the class of interest is commmonly in the "minority" of an imbalanced dataset. That certainly proved relevant here, with the wildly unbalanced and small amount of fraudulent transactions actually (under 10,00) in a sea of over 6 million datapoints. My plan was to reduce as much noise as possible, and to trim the dataset down to only what was necessary to create a model for capturing as many fraudulent transactions as possible. 

Because of the multicollinearity, I dropped the raw columns for old/new Orig/Dest, and combined the correlated pairs into 'orig_balance_sent' and 'dest_balance_received'. Because I learned that 'TRANSFER' and 'CASH_OUT' were the only transaction types to be flagged/marked as fraud, I decided to remove the other transaction types that I deemed unnecessary for predicting fraud in the model.


iii. **Which hyperparameter tuning strategy did you use? Grid-search or random-search? Why?**

Because I chose Random Forest as the model for my classifier, I followed up with Random-search for the hyperparameter tuning strategy. RandomizedSearchCV is a more efficient tool than Grid-search, and I was seeking any way to increase the speed of the evaluation. Random-search is also stronger with non-linear datasets, which this dataset ended up being. Random-search can predict findings that a Grid-search might end up missing in a non-linear dataset. 

iv. **How did your model's performance change after discovering optimal hyperparameters?** 

Unfortunately, I ran into trouble with both pushing and committing my repo, as well as getting results from my hyperparameter tuning. I knew the raw csv was too large to be pushed to Github, but I didn't think to add the processed csv to .gitignore until it was too late, causing my push to fail and Github to send me an error. Github has a procedure where files over 100MB are forced to fail the push. The raw data was over 400MB; my processed data was just over 100MB, which triggered the failure.

I attempted to resolve the issue by adding the new csv to .gitignore, removing the large file from the entire commit memory, but I was unable to in time. Thus, the reason for this current Backup edition!

The other large issue I ran into was also because of the file size. I was not able to run the code for Random-search with my parameters. VScode kept freezing, getting stuck, and would fail to complete the process. I tried to limit the scope of depth, reduce the size of 'n_estimators', and balance the class weight, but couldn't find a way to push through and discover the best scores as well as I'd liked.

v. **What was your final F1 Score? And what is your interpretation of the precision metric vs the recall metric?**

My final F1 score was .83, and the macro avg F1 score was 0.92. I would say these are very strong scores for my first classification model as a beginner, while still leaving room for improvement. I'm disappointed I wasn't able to figure out how to optimize and receive the best scores, but I'm still satisfied overall with how this process unfolded, and how much I learned from this machine-learning task. 

My precision score was 0.79, or 79%, and recall score was 0.88, or 88%. My model was able to predict about 80% of fraudulent transaction correctly, and it recalled almost 90% of the fraudulent cases correctly. I'd like to troubleshoot where I went wrong, fix my initial Repo, and see if I could improv upon my model as soon as possible!
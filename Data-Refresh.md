<!-- META products: [CE, LE, EE, UE, TE] -->


In the bottom left part of the Data editor, you can find the toolbar with actions:
![image](https://user-images.githubusercontent.com/20579256/203996035-f967687c-95bb-4ebf-bcc4-11ba6976bb1f.png)

Refreshing is necessary if the database contains changes made by other users working on it simultaneously with you, and you want to see them in your DBeaver window. To refresh data manually, right-click anywhere in the data table and click ![image](https://user-images.githubusercontent.com/20579256/203995457-b755081f-18d4-46e8-b998-56a7ebd1eba2.png) on the context menu or press <kbd>F5</kbd>.

## Auto refresh
You can also schedule auto-refresh to happen regularly. To auto-refresh the database on schedule:

Click on the arrow in the auto-refresh button
![image](https://user-images.githubusercontent.com/20579256/203995457-b755081f-18d4-46e8-b998-56a7ebd1eba2.png).
Now you can configure auto refresh in the two following ways:
### 1 - Use a predetermined duration
You can select via choosing an available predetermined period in the context menu.

> ![image](https://user-images.githubusercontent.com/20579256/203997905-7662c487-743c-45ef-8704-ad6dc88e1b5a.png)

### 2 - Set your duration
You can set your time duration between refreshes. To do that, select
![image](https://user-images.githubusercontent.com/20579256/204000833-1c185296-5fde-4425-93ed-c1e26bc1f86f.png).The Auto-refresh configuration dialog box will open:

> ![image](https://user-images.githubusercontent.com/20579256/203996140-4b3267ea-0d29-45a2-bdf8-0c60208a48a3.png)

> a) Set **Interval** in seconds.
> b) Select the **Stop on error** checkbox if you want the refresh to stop when it encounters an error or clear it if the refresh should ignore mistakes.
> c) Click **OK**.

When you perform either of these two alternative options above, the system starts refreshing the data as scheduled, and the Configure auto-refresh button changes to the **Stop auto-refresh** button ![image](https://user-images.githubusercontent.com/20579256/204000522-e140952e-a256-42e5-8e15-ef4b71e5e331.png). To stop the auto-refresh, click the **Stop auto-refresh** button or the arrow next to it and click **Stop** on the auto-refresh menu.

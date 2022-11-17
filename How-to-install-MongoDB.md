# Errors you might run into before setting up MongoDB

When running ```npm run dev``` you might notice this error pop-up:

![image](https://user-images.githubusercontent.com/75544234/202344070-a854e0a6-0c4f-4cc2-9e1e-b5a595906761.png)

This means that you do not have a ```.env``` file configured along with MongoDB

## This guide will help you set up MongoDB and your environmental variables

### Step 1: Create an .env file in your project root

Simply create a new file and name it ```.env```

![image](https://user-images.githubusercontent.com/75544234/202344397-89d39a72-780c-4dc2-92df-d10adbd5f94c.png)

It should automatically be greyed out and not included in any future commits/pushes.

### Step 2: Create a shared database cluster using Mongo Atlas

1. Go to [Mongo Atlas](https://www.mongodb.com/try?tck=community_atlas_ct) and create a new account.

2. Create a **Shared** Cluster: 

![image](https://user-images.githubusercontent.com/75544234/202345013-c955e90b-45e2-4ab9-8eb5-1b55563a7ad2.png)

3. Choose **AWS, Oregon, (us-west2)**

![image](https://user-images.githubusercontent.com/75544234/202345514-d1509f1b-da7a-4d9f-8667-aca349c958f3.png)


4. Change the cluster name to **textbook-marketplace**

![image](https://user-images.githubusercontent.com/75544234/202345494-5a0235ae-332b-47e1-bd6d-ac8e5c7fb533.png)

5. Create a su (super user) 

![image](https://user-images.githubusercontent.com/75544234/202345831-94f02add-d578-4024-871a-d58971ce8aa6.png)

6. Select **My Local Environment** under _Where would you like to connect from?_

![image](https://user-images.githubusercontent.com/75544234/202345990-74c93232-385e-42e3-8b7e-91175f4a6f89.png)

7. Allow access from anywhere

add the IP address ```0.0.0.0/0``` to your **Access list**

![image](https://user-images.githubusercontent.com/75544234/202346065-b9ed326d-317e-4f12-bd49-62239433e6a2.png)


### Step 3: Connect your local environment with your cluster

1. Click ***Connect***

![image](https://user-images.githubusercontent.com/75544234/202346723-85e14936-f734-4f28-8ff8-43bff78b31d1.png)


2. Connect using MongoDB Compass

![image](https://user-images.githubusercontent.com/75544234/202346787-3b5074c3-5793-44f3-a603-a9c6c6202c56.png)

3. Download MongoDB Compass and paste the server link under a ***New Connection*** and hit ***Connect***

![image](https://user-images.githubusercontent.com/75544234/202346899-1098fe3d-418e-4156-be6a-eff2d25dfca5.png)

![image](https://user-images.githubusercontent.com/75544234/202346938-f952ccac-7d17-4fd8-8516-3077a75fc987.png)

### Step 4: Add Mongodb URI to code

1. Copy the same server address to a new variable in your ```.env``` file under the name ```MONGODB_URI=```

2. Replace <password> with the password you assigned in your cluster for your super user.

![image](https://user-images.githubusercontent.com/75544234/202347213-7b76c7ba-4fea-4b15-a55c-d5e69400132a.png)

3. Run ```npm run dev```, and you will now be connected to your mongodb cluster



RxMisInfoCheck
===============

## Background
People around the world are taking fake medical drugs without any knowledge. They might get persuaded by fake news that circulates in social media especially during pandemics or from some other people. Sometimes doctors also in very rare situations prescribe a medical drug that is still in trials. These medical drugs might not be approved by the government, but people take them without verification. According to (Centres for disease control and prevention, n.d.), the problem is that low to medium-income countries see 9%-41% of counterfeit drugs compared to high-income countries like the US where less than 1% of drugs sold are counterfeit. If the fake news regarding fake drugs circulates in low to medium-income countries, people consume it without any understanding of whether the drug/medication provided is government-approved or not. It is like companies with the help of doctors test their newly created drugs on the people as most people don’t know about medicine. Doctors also prescribe development drugs as medication to patients without any clear verification of the drug by the government. An interesting statistic from cite: (Article on fake drugs originating from India, n.d.), 35% of the world’s fake drugs originates from India. From this, we can infer that a significant number of fake drugs are being circulated in India without government approval. With 1.3 billion people, we can observe a huge set of the population is at risk of taking fake drugs. It is important for people to verify the medical drugs before they take in their respective countries.


## Justification
As stated above, counterfeit drugs are increasing in many countries which is bad. The bad is like viruses, they communicate with one another. We need to help people understand the drug they are taking is legitimate or not, we shall provide the medical drug details and tell whether it is legitimate or not. With that information, even with the different ages, people shall understand whether the drug they see is government-approved, what it acts like, side effects it causes. People must start practicing this culture of verifying the drug they see which reduces the fake news and doctors’ prescription of fake medical drugs to a greater extent.

## Solution
The solution is to provide an application that helps general people to look for the medical drug. People can provide the name of the drug and verify whether it is fake or real. Along with the legitimacy, we can also provide the details of why the drug is used, its side effects, etc. We also provide browser extensions and user scripts for quick access to applications. Always check with a doctor based on the result. RxMisInfoCheck has a browser extension as well. Please add it to your browser for faster results. You can also use the user script provided, and add it to tamper monkey.



## Architecture
- ![Architecture Diagram](https://github.com/sngrmvj/RxMisInfoCheck/blob/master/assets/Architecture.png)

## Web application
- A web page provides us a better view of the search and details of the medical drug we search for. A bulk search of medical drugs is available. It is restricted to 5 items per search irrespective of the criteria.
- The tech stack includes:
    - **Frontend**
        - Frontend of the application is developed using `ReactJs`. 
        - It has 3 screens
            - The Main screen - Helps you to search for the medical drug based on the brand name or NDC code criteria.
            - Bulk search screen - Helps you search 5 items of the medical drugs at a time. 
            - About screen - Gives a brief description of the application and a demo video of how to use it.
    - **Backend**
        - The backend of the application is developed using `Python flask`
        - It has the REST API architecture that helps us to query the details of the medical drug.
        - It queries the FDA database to fetch the details. If not found returns the `NOT FOUND` response back to the user.
        - APIs
            - Medical drug search API
            - Bulk search API
            - Recently searched API
    - **Redis**
        - We have a cache in place just to avoid failure from the FDA database. 
        - Redis is connected to the backend, where the recently searched item gets stored in the Redis along with the result.
        - The eviction policy is we are storing only 20 items in the Redis.
            - Once the new item is searched which is not there in the 20 items, the least recently used gets removed and the new one gets added.
        - We use Redis to display the details of the recently searched items.
    - **Deployment**
        - Web application is deployed into `Azure` 
        - `Azure` services 
            - Container Apps
            - Azure Container Registry
            - Redis Service
        - For Browser extension and user script we are utilizing the backend deployed in the container apps.
- CICD to this application is enabled in GitHub actions of this repo to keep the image into container registry of Azure and spin up new revision of container apps.



## Browser Extension
- The idea of having the browser extension is, users can add the extension to their browser and quickly search for the medical drug.
- It allows only one search at a time as it is an extension.
- It is developed using `ReactJs` with a single-page application.
- It utilizes the backend APIs of the web page deployed in `Azure` for the result.
- Please check the link to the extension and snapshots below.


## User Script
- User script for the RxMisInfoCheck is available. It provides the same features as the browser extension. 
- The idea of having the user script is we can have this application added to the DOM of certain websites alone but not to the complete browser. 
- Doctors of certain organizations can have this enabled for their websites rather than having it as a browser extension.
- With this, we can say that it can be accessed via VPN, and the developers of the organization's website don't have to integrate this mandatorily. 
- You can run this script using `tampermonkey`. Check the `rxmisinfocheck-userscript` folder
- With `tampermonkey` can switch it on and off at any time.


## Links
- Browser Extension 
    - > https://bit.ly/3UnBcSN

## Snapshots
- **WebPage**
    - ![Main Search Page](https://github.com/sngrmvj/RxMisInfoCheck/blob/master/assets/Main.png "Main Page preview")
    - ![Bulk Search Page 1](https://github.com/sngrmvj/RxMisInfoCheck/blob/master/assets/Bulk_1.png "Bulk search preview")
    - ![Bulk Search Page 2](https://github.com/sngrmvj/RxMisInfoCheck/blob/master/assets/Bulk_2.png "Bulk search result")
- **Browser Extension**
    - ![Browser Extension Drug Found](https://github.com/sngrmvj/RxMisInfoCheck/blob/master/assets/BEx-1.png "Browser Extensions Drug Found")
    - ![Browser Extension Not Found](https://github.com/sngrmvj/RxMisInfoCheck/blob/master/assets/BEx-2.png "Browser Extensions Drug Not Found")
- **User Script**
    - ![User Script 1](https://github.com/sngrmvj/RxMisInfoCheck/blob/master/assets/User-Script_1.png "User Script 1")
    - ![User Script 2](https://github.com/sngrmvj/RxMisInfoCheck/blob/master/assets/User-Script_2.png "User Script 2")
    - ![User Script 3](https://github.com/sngrmvj/RxMisInfoCheck/blob/master/assets/User-Script_3.png "User Script 3")

## Future Work
- Scan of the medicine using google scan apis in the android or any other apis and check whether the medicine is fake or real

## References
- > https://theconversation.com/misinformation-about-illicit-drugs-is-spreading-on-social-media-and-the-consequences-could-be-dangerous-146637
- > https://www.altaloma.com/how-is-the-misinformation-of-drugs-taking-over-social-media/
- > https://www.thepharmaletter.com/article/made-in-india-35-of-world-s-fake-drugs-claim
- > https://wwwnc.cdc.gov/travel/page/counterfeit-medicine

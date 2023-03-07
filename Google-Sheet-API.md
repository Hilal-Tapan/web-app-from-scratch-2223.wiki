### Ben Borgers tutorial
I did this using the 'Ben Borgers' [tutorial](https://github.com/benborgers/opensheet#readme).

1. The api is based on a Google sheet that I have to create and then enter data.
2. Then I published this Google sheet on the web.
3. After this I made a Json file so that I could use it in the back-end.

![Voorbeeld](https://github.com/Hilal-Tapan/web-app-from-scratch-2223/blob/main/user-stories/images/ben-borgers.png)

4. For this I used the API link from the tutorial:   ```https://opensheet.elk.sh/spreadsheet_id/tab_name```
5. To this I added my id from my Google web sheet:  ```https://opensheet.elk.sh/12nr4W-RHpvhnw76MCZZtujYHqP1qIU28ExM4oXQfzys/blad1```
6. From this you will receive your json file and you can start fetching!

***

### Fetching the API
```export const fetchData = () => {
    const url = 'https://opensheet.elk.sh/12nr4W-RHpvhnw76MCZZtujYHqP1qIU28ExM4oXQfzys/blad1';
    // const url = 'https://opensheet.elk.sh/12nr4W-RHpvhnw7jdfhdhdf6MCZZtujYHqP1qIU28ExM4oXQfzys/blad1';

    const data = fetch(url)
    
    .then(response => response.json())

    .then((data) => {
        // Deze voor als hij kan fetchen maar niks binnen haalt -robert
        if(data.error) {
            handleFetchError(deQuote, data.error);
            return;
        }

        console.log(data);
  
        // random quotes genereren
        const index = Math.floor(Math.random() * data.length);
        console.log(index);
  
        // Loading state + progressive enhancement
        setTimeout(() => {
        //   loader.classList.remove('display')
          stopLoading();

          // data veranderen
          changeTitel(data[index].author);
          changeQuote(data[index].quote);
        }, 1000);
  
        // data veranderen oude plek
        // changeTitel(data[index].author);
        // changeQuote(data[index].quote);
      })
      // error state 
      .catch(err => {
        //   console.log(deQuote)
        //   console.log('failed')
          handleFetchError(deQuote, err);
      });
  };```
//SIMPLE PRACTICE

async function fetchAndRender(url) {
    try {
        const data = await fetchJSON(url);
        renderData(data); 
    } catch (err) {
        renderError(err);
    }


    fetchJSON(url)
      .then(data => {
        renderData(data);
      })
      .catch(err => {
        renderError(err);
      });
  }
  

//MORE COMPLEX PRACTICE

async function fetchAndRender(url, otherUrl) {
    try {
        const data = await fetchJSON(url);
        renderData(data);
        const otherData = await fetchJSON(otherUrl);
        renderOtherData(otherData); 
    } catch (err) {
        renderError(err);
    }


    fetchJSON(url)
      .then(data => {
        renderData(data);
        return fetchJSON(otherUrl);
      })
      .then(otherData => {
        renderOtherData(otherData);
      })
      .catch(err => {
        renderError(err);
      });
  }

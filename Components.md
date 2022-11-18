## Accordion
<p class="description">The Accordion component is dynamic and can generate a Basic Accordion or Accordion list depending on the value of the `type` prop.</p>

Props:   

### Basic Accordion
```
<Accordion
  summaryStr={'Here is a summary'}
  contentArr={['Here is some text for body #1', 'Here is more text for another paragraph']}
/>
````
   
### Accordion List
```
<Accordion
  type={'list'}
  contentArr={
    [
      {
        heading: 'Item 1',
        content: 'Content for item 1'
      },
      {
        heading: 'Item 2',
        content: 'Content for item 2'
      }
    ]
  }
/>
``` 
## Alert
The Alert component is dynamic and can generate different alerts based on the `alertLevel` value. Hyperlinks can be added by including `buttonHref` and `buttonText` values.  
```
<Alert
  alertLevel={'info'}
  alertText={'We\'ve made some changes that might impact your experience.'}
  buttonHref={'https://google.com'}
  buttonText={'Learn more'}
/>
``` 

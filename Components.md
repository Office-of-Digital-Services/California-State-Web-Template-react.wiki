## Accordion
<p class="description">The Accordion component is dynamic and can generate a Basic Accordion or Accordion List depending on the value of the `type` prop.</p> 

### Basic Accordion
```
<Accordion
  summaryStr={'Here is a summary'}
  contentArr={
    [
      'Here is some text for body #1',
      'Here is more text for another paragraph'
    ]
  }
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
<div>
<h3>Props</h3>
<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Default</th>
<th>Description</th>
</tr>
<tr>
<td><code>type</code></td>
<td><code>string</code></td>
<td><code></code></td>
<td>Set to 'list' for Accordion List.</td>
</tr>
<tr>
<td><code>summaryStr</code></td>
<td><code>string</code></td>
<td><code></code></td>
<td>Sets summary text for Basic Accordion.</td>
</tr>
<tr>
<td><code>contentArr</code></td>
<td><code>array</code></td>
<td><code></code></td>
<td>
  <p>For Basic Accordion: Each array index generates a paragraph containing the array index value.</p>
  <p>For Accordion List: Each array index contains an Object with 'heading' and 'content' key value pairs.</p>
  </td>
</tr>
</table>
</div> 

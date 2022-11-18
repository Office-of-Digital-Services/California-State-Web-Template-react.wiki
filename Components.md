## Accordion
The Accordion component is dynamic and can generate a Basic Accordion or Accordion list depending on the value of the `type` prop.
### Basic Accordion
`
<Accordion
  summaryStr={'Here is a summary'}
  bodyArr={['Here is some text for body #1', 'Here is more text for another paragraph']}
/>
`
   ### Accordion List
`
<Accordion
  type={'list'}
  contentObj={[{
  heading: 'Item 1',
  content: 'Content for item 1'
  },
          {
            heading: 'Item 2',
            content: 'Content for item 2'
          }
          ]}
        />
`
### Footer
<p>The Footer is a static component containing links that are universal to California state agencies.</p>

```
<Footer />
```

### Header
<p>The Header component contains static and dynamic Structure elements. The SiteHeader and SiteNavigation can be customized by passing in props.
 </p>

 ```
 <Header />
 ```

 ### MobileControls
 <p>The MobileControls component is static and contains elements needed for mobile devices.</p>

 ```
 <MobileControls />
 ```

 ### SiteFooter
 <p>The SiteFooter component is dynamic and can be customized using the <code>contentArr</code> prop.</p>

 ```
<SiteFooter 
 contentArr = [
    {
      title: 'Column Title',
      linkArr: [
        { href: '#', title: 'Link title' },
        { href: '#', title: 'Link title' },
      ]
    },
    {
      title: 'Column Title',
      linkArr: [
        { href: '#', title: 'Link title' },
        { href: 'https://cdt.ca.gov/', title: 'External link title' },
      ]
    },
    {
      title: 'Column Title',
      linkArr: [
        { href: '#', title: 'Link title' },
        { href: '#', title: 'Link title' }
      ]
    }
  ]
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
<td><code>contentArr</code></td>
<td><code>array</code></td>
<td><code></code></td>
<td>An array containing the following keys:
<ul>
<li><code>title</code><br />Sets title for column</li>
<li><code>linkArr</code><br />An array of objects containing <code>href</code> and <code>title</code></li>
</ul>
</td>
</tr>
</table>
</div>
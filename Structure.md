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

## SiteHeader
<p>The SiteHeader component is dynamic and can be customized using props</p>

```
<SiteHeader
  departmentText={'Web Template'}
  stateText={'State of California'}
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
<td><code>departmentText</code></td>
<td><code>string</code></td>
<td><code></code></td>
<td>Sets the value of the department text.</td>
</tr>
<tr>
<td><code>stateText</code></td>
<td><code>string</code></td>
<td><code></code></td>
<td>Sets the value of the state text.</td>
</tr>
</table>
</div>

## SiteNavigation
<p>The SiteNavigation component is dynamic and can be customized using props</p>

### Single Level Menu
```
<SiteNavigation
  type={'single'}
  contentArr={[
    { href: '#', text: 'Nav Link 1' },
    { href: '#', text: 'Nav Link 2' },
    { href: '#', text: 'Nav Link 3' },
    { href: '#', text: 'Nav Link 4' }
  ]}
/>
```

### Dropdown Menu
```
<SiteNavigation
  type={'dropdown'}
  contentArr={[
    {
      navHeader: 'Testing',
      navBodyArr: [
        { title: 'Site 1', href: 'www.google.com' },
        { title: 'Site 2', href: 'www.google.com' },
        { title: 'Site 3', href: 'www.google.com' }
      ]
    },
    {
      navHeader: 'Testing 2',
      navBodyArr: [
        { title: 'Site 2-1', href: 'www.google.com' },
        { title: 'Site 2-2', href: 'www.google.com' },
        { title: 'Site 2-3', href: 'www.google.com' }
      ]
    }
  ]}
/>
```

### Megamenu
```
<SiteNavigation
  type={'megamenu'}
  contentArr={[
    {
      hasBorder: false,
      navHeader: 'Testing',
      navBodyArr: [
        { title: 'Site 1', href: 'www.google.com', body: 'Test body', icon: 'ca-gov-icon-online-services' },
        { title: 'Site 2', href: 'www.google.com', body: 'Test body', icon: 'ca-gov-icon-online-services' },
        { title: 'Site 3', href: 'www.google.com', body: 'Test body', icon: 'ca-gov-icon-online-services' }
      ]
    },
    {
      hasBorder: true,
      navHeader: 'Testing',
      navBodyArr: [
        { title: 'Site 1', href: 'www.google.com', body: 'Test body', icon: 'ca-gov-icon-online-services' },
        { title: 'Site 2', href: 'www.google.com', body: 'Test body', icon: 'ca-gov-icon-online-services' },
        { title: 'Site 3', href: 'www.google.com', body: 'Test body', icon: 'ca-gov-icon-online-services' }
      ]
    }
  ]}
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
<td>Sets the type of Navigation component to use.
  <ul>
  <li>dropdown</li>
  <li>megamenu</li>
  <li>single</li>
  </ul>
</td>
</tr>
<tr>
<td><code>contentArr</code></td>
<td><code>array</code></td>
<td><code></code></td>
<td>An array of objects containing key/value pairs for the type of Navigation component specified.   

<br>
<p>Single Level Menu:</p>
<ul>
  <li>href</li>
  <li>text</li>
</ul> 

<br>
<p>Dropdown Menu:</p>
<ul>
  <li>navHeader</li>
  <li>navBodyArr
  <ul>
    <li>href</li>
    <li>title</li>
  </ul>
  </li>
</ul>

<br>
<p>Megamenu:</p>
<ul>
  <li>hasBorder</li>
  <li>navHeader</li>
  <li>navBodyArr
  <ul>
    <li>body</li>
    <li>href</li>
    <li>icon</li>
    <li>title</li>
  </ul>
  </li>
</ul>

</td>
</tr>
</table>
</div>
<h1>IKEA Gifting: Customer Analytics and RFM Segmentation</h1>

<p><i>An end to end data analytics project using SQL, Python, and Power BI </i> </p>


<h2>Disclaimer</h2>
<p>
IKEA Gifting is a fictional company name created for this educational portfolio project. It is not affiliated with, endorsed by, or representative of the real IKEA corporation in any way. All financial figures, customer counts, and business metrics shown in this project are derived entirely from a public, anonymized transactional dataset and do not reflect any real company's actual performance. The IKEA visual branding used in the dashboard is for design and storytelling purposes only.
  </p>
  <hr>

<h2>Project Overview</h2>
<p>This project simulates a real world analytics engagement for a fictional UK based gifting and home decor ecommerce brand, IKEA Gifting. The goal was to take raw, messy transactional data all the way through to a decision ready business intelligence dashboard, using the same workflow a data analyst would follow inside a real company: define the business problem first, clean and validate the data in SQL, build the analytical logic in Python, and deliver the insight through an interactive Power BI report.

Built as part of a public tutorial series to teach SQL, Python, and Power BI together as one connected skillset, rather than as three isolated topics.</p>
<hr>

<h2>Business Problem</h2>
<p>The business wants to identify its most valuable customers and reduce churn among customers who are at risk of leaving. Leadership currently has no structured view of customer value, so retention efforts are reactive instead of targeted.</p>

<h2>Business Questions Answered</h2>
<ul>
  <li>
    Who are our most valuable customers, and how much revenue do they actually contribute?  /li>
   <li>Which customers have gone quiet and are at risk of churning?  </li>
   <li>How does customer value and retention trend across time, by month, quarter, and year?   </li>
   <li>How does customer value and churn differ across geographic markets?   </li>
   <li>What specific, concrete actions should the business take for each customer segment?   </li>
  </li>
</ul>

<h2>Key Findings</h2>
<ul>
<li>Champions represent roughly 22% of the customer base but generate close to 68% of total revenue — a clear 80/20 concentration.</li>
<li>Overall churn sits at 50.86% (90 day inactivity threshold), indicating retention is a significant, not marginal, business risk.</li>
<li>Average customer value varies sharply by segment, from a few hundred for Lost customers to several thousand for Champions.</li>
<li>Revenue shows clear seasonal spikes in Q4, consistent with a gifting focused product category.</li>
</ul>

<h2>Data Source</h2>
<p>Online Retail II, UCI Machine Learning Repository, donated by Daqing Chen. A real, anonymized transactional dataset from a UK based, non store online retailer selling all occasion gift ware, covering December 2009 to December 2011. 1,067,371 raw transaction rows across two sheets. Licensed under Creative Commons Attribution 4.0 International.</p>

<hr>
<h2>Tools and Tech Stack</h2>

<table>
  <thead>
    <tr>
      <th>Tool</th>
      <th>Purpose in this project</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>SQL Server / SSMS</td>
      <td>Data import, cleaning, deduplication, and exploratory querying on the full 1M+ row dataset</td>
    </tr>
    <tr>
      <td>Python (pandas)</td>
      <td>RFM calculation, customer scoring, segmentation logic, and churn flagging</td>
    </tr>
    <tr>
      <td>Jupyter Notebook</td>
      <td>Interactive development environment for the Python analysis</td>
    </tr>
    <tr>
      <td>Power BI Desktop</td>
      <td>Three-page interactive dashboard: executive summary and RFM deep dive</td>
    </tr>
    <tr>
      <td>DAX</td>
      <td>Measures for customer counts, revenue totals, and average customer value</td>
    </tr>
  </tbody>
</table>


<h2>Core Concepts Demonstrated</h2>


<ul>
  <li>
    <strong>RFM Analysis</strong> — scoring customers on Recency, Frequency, and
    Monetary value to quantify customer worth on a comparable scale
  </li>
  <li>
    <strong>Customer Segmentation</strong> — translating raw RFM scores into
    business meaningful groups (Champions, Loyal, At Risk, New, Needs Attention, Lost)
  </li>
  <li>
    <strong>Churn Definition and Flagging</strong> — applying a fixed inactivity
    threshold to identify customers at risk of lapsing
  </li>
  <li>
    <strong>Data Quality Handling</strong> — resolving mixed date formats, invalid
    type conversions, and duplicate detection using SQL window functions
  </li>
  <li>
    <strong>Dimensional Modeling for BI</strong> — structuring a single unified
    table so multiple report pages can share one clean source without manual relationships
  </li>
  <li>
    <strong>Interactive BI Design</strong> — slicers, bookmark-based toggles, and
    a multi-page navigation structure inside Power BI
  </li>
</ul>
<hr>

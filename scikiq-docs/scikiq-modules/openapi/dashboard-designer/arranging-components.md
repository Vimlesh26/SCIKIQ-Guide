---
icon: laptop-binary
---

# Arranging Components

***

### Instructions for Using this Page

* Click on an image to view it in a larger and clearer format.
* The inputs shown in the images are for example purposes only. You must enter the correct and actual data.

***

### Overview

The Dashboard Designer provides various options to select, move, arrange, and manage components on the canvas. You can customize the dashboard layout by repositioning components, aligning and resizing them, grouping related components, and controlling their display order and visibility.&#x20;

The Layers panel provides a centralized view for managing components, while Bookmarks allow you to save configurations containing all or selected components for future reference and reuse.

***

### Arranging Components

As part of arranging components on the canvas, you can [select and move components](arranging-components.md#selecting-and-moving-components), [manage component groups](arranging-components.md#managing-component-groups), [manage layers](arranging-components.md#managing-layers), and [manage bookmarks](arranging-components.md#managing-bookmarks).

Expand the respective sections below to view step-by-step instructions for each operation.

{% tabs %}
{% tab title="Selecting and Moving Components" %}
**Overview**

You can drag and reposition dashboard components on the canvas to customize the layout. This enables to arrange elements such as KPI cards, charts, tables, and filters to create a logical information flow, improve readability, and optimize canvas space.

**Procedure**

The below step-by-step instructions help you understand how to select and move the components:

{% stepper %}
{% step %}
**Navigate to Dashboard Designer Page**

1. On the **SCIKIQ left menu**, go to **SCIKIQ Consume**, and then click **Dashboard Designer**.

<figure><img src="../../../.gitbook/assets/image (3261).png" alt=""><figcaption></figcaption></figure>

The **Dashboard Designer** Page is displayed.
{% endstep %}

{% step %}
**Select a Template**

* On the **Dashboard Designer** Page, select either an **inbuilt template** or **custom template.** For example, **custom template.**

<figure><img src="../../../.gitbook/assets/image (3296).png" alt=""><figcaption></figcaption></figure>

The **Source Data** fields are activated on the left pane.
{% endstep %}

{% step %}
**Select Source Data**

1. From the **Source Data** drop-down box, select either **Dataset** or **Direct Table.** For example, Dataset.
2. Next, from the  **Dataset** drop-down box, select the required **dataset**.&#x20;

The **Styling Panel** is activated.
{% endstep %}

{% step %}
**Drag a Component** **to Canvas** **and Add Dimensions and Metrics**

1. From the **Styling Panel,** drag the required component onto the canvas. For example, Vertical Bar.
2. Add **dimensions** and **metrics** to the component.
3. Click the **Fetch Data** button.&#x20;
4. Similarly, add other required components to the canvas.
{% endstep %}

{% step %}
**Moving a Component Manually**

1. On the **Canvas**, select the required **Component**.

The selected component is highlighted with a blue border.

2. Drag the component to the required place.
{% endstep %}

{% step %}
**Moving a Component Using Coordinates**

1. Under the Styling Panel, click the Styling icon.
2. Scroll down to **Position and Size**, and then change the **X and Y coordinates** as required. See the below image.

<figure><img src="../../../.gitbook/assets/image (3297).png" alt=""><figcaption></figcaption></figure>
{% endstep %}

{% step %}
**Moving Multiple Components Together**&#x20;

1. On the **Canvas**, select the components by pressing **Ctrl+Click** or **dragging a box** around them.
2. Drag the selected components manually.

> <mark style="color:red;">**Note:**</mark> You cannot move multiple components using X and Y coordinates.
{% endstep %}

{% step %}
**Moving a Group of Components Together**&#x20;

1. From the **Styling Panel,** drag the **Group Widget** on to the **Canvas**.
2. Inside the **Group Widget**, place the required components.

Once placed inside the **Group Widget**, the components become a group.

> <mark style="color:red;">**Note:**</mark>&#x20;
>
> * Ensure that the component is placed entirely within the Group Widget frame to include it in the group.&#x20;
> * To remove a component from the group, drag it slightly outside the Group Widget frame.

3. Drag the group either **manually** or using  **X and Y coordinates.**&#x20;

<figure><img src="../../../.gitbook/assets/image (3260).png" alt=""><figcaption></figcaption></figure>
{% endstep %}
{% endstepper %}
{% endtab %}

{% tab title="Managing Component Groups" %}
**Overview**

You can manage component groups by grouping multiple components, ungrouping previously grouped components, and merging existing groups. These operations help you organize related components, manage them together, and maintain a consistent dashboard layout.

**Procedure**

The below step-by-step instructions help you understand how to manage group the components:

{% stepper %}
{% step %}
**Creating a Component Group**

Grouping allows you to combine multiple dashboard components into a single unit. This makes it easier to move and organize related components on the canvas while maintaining their relative positions and layout.

**Procedure**

1. On the **Canvas**, select each **component** either by pressing **Ctrl+Click** on your keyboard or **dragging a box** around them.

The components are selected and a toolbar is displayed containing **Group** and **Ungroup** buttons.

2. After selecting the components, click either the **Group** button on the toolbar or press **CTRL+G** on your keyboard.&#x20;

The selected components are grouped, as indicated by a dashed border surrounding them. See the image below.

<figure><img src="../../../.gitbook/assets/image (3262).png" alt=""><figcaption></figcaption></figure>
{% endstep %}

{% step %}
**Ungrouping a Component Group**

* To ungroup a component Group, click either the **Ungroup** button on the toolbar or press **CTRL+Shift+G** on your keyboard. See the image below.

<figure><img src="../../../.gitbook/assets/image (3264).png" alt=""><figcaption></figcaption></figure>

The components are ungrouped.
{% endstep %}

{% step %}
**Adding New Member to a Component Group**

1. Drag a **new component** onto the canvas. For example, Pie chart.
2. Select either both the existing group and the new component or **dragging a box** around them.&#x20;

Both the existing group and the new component are selected and **Add to Group** button is displayed on the toolbar.

3. On the toolbar, click the **Add to Group** button or press **CTRL+G** on your keyboard. Refer to the below image for **Add to Group** button.

<figure><img src="../../../.gitbook/assets/image (3265).png" alt=""><figcaption></figcaption></figure>

The new component (in this example, it is pie chart) is added to the group and indicated by a dashed border surrounding them. See the below image.

<figure><img src="../../../.gitbook/assets/image (3269).png" alt=""><figcaption></figcaption></figure>

> <mark style="color:red;">**Note:**</mark> The addition of a new member is also reflected in the updated member count displayed on the **Members** button, located next to the **Ungroup** button on the toolbar. See the below image.
>
> ![](<../../../.gitbook/assets/image (3268).png>)
{% endstep %}

{% step %}
**Removing a Component from a Group**

1. To remove a component from a Group, click either the **Ungroup** button on the toolbar or press **CTRL+Shift+G** on your keyboard.

The compoments are grouped.

2. Set aside the component you want to remove and group the remaining components again.
{% endstep %}

{% step %}
**Moving a Component Group into a Group Widget**

> <mark style="color:red;">**Note:**</mark> A Group Widget generally acts as a container within which users can place multiple components or even previously grouped components.

1. From the **Styling Panel,** drag the **Group Widget** on to the **Canvas**.
2. Inside the **Group Widget**, place the required components.

Once placed inside the **Group Widget**, the components become a group.

> <mark style="color:red;">**Note:**</mark>&#x20;
>
> * Ensure that the component is placed entirely within the Group Widget frame to include it in the group.&#x20;
> * To remove a component from the group, drag it slightly outside the Group Widget frame.

3. Drag the group either **manually** or using  **X and Y coordinates.**&#x20;

<figure><img src="../../../.gitbook/assets/image (3271).png" alt=""><figcaption></figcaption></figure>
{% endstep %}

{% step %}
**Merging Component Groups**

1. On the Canvas, select the groups by **dragging a box** around them.

The Tool Bar is displayed with **Merge into Group** button.

2. On the **Tool Bar**, click the **Merge into Group** button.

<figure><img src="../../../.gitbook/assets/image (3272).png" alt=""><figcaption></figcaption></figure>

The groups are merged.

3. To ungroup, click the **Ungroup button** on the **Tool Bar.**
{% endstep %}
{% endstepper %}


{% endtab %}

{% tab title="Managing Layers" %}
**Overview**

The **Layers** panel provides a centralized view of all components on the dashboard canvas. It allows to identify, select, organize, and manage components without having to locate each component directly on the canvas.

**Procedure**

{% stepper %}
{% step %}
**Showing/Hiding a Component**

1. On the **Dashboard Designer**, click the **Layers** button on the top.

<figure><img src="../../../.gitbook/assets/image (3273).png" alt=""><figcaption></figcaption></figure>

The Layers Panel is displayed.

2. On the **Canvas**, click the component, which you want to hide. For example, Pie Chart.

<figure><img src="../../../.gitbook/assets/image (3274).png" alt=""><figcaption></figcaption></figure>

3. Go to the **Layers Panel**, and then click the **Hide** icon corresponding to that component.

<figure><img src="../../../.gitbook/assets/image (3276).png" alt=""><figcaption></figcaption></figure>

The component is hidden.

4. To view the hidden component again, click the **Show** icon corresponding to that component.

The component is visible.
{% endstep %}

{% step %}
**Making Changes to a Component**

1. On the **Canvas**, click the component, which you want to edit. For example, Vertical Stack Bar Chart.
2. Go to the **Layers Panel**, and then click the **Edit** icon corresponding to that component. See the below image.

<figure><img src="../../../.gitbook/assets/image (3277).png" alt=""><figcaption></figcaption></figure>

The **Styling Panel** is displayed.

3. On the **Styling Panel,** make the required modificaitons. For example, changing the number of records.
4. Click the **Fetch Data** button.

The component is modified.
{% endstep %}

{% step %}
**Sendng a Component to the Bottom**

You can change the layer order by moving a component one layer up or down, bringing it to the top, or sending it to the bottom.

1. On the **Canvas**, select the component, which you want to send to the bottom.
2. Go to the **Layers Panel**, and then click the **Send to Bottom** arrow. For example, Horizontal Bar Chart.

<figure><img src="../../../.gitbook/assets/image (3278).png" alt=""><figcaption></figcaption></figure>

The component is sent to bottom. See the below image.
{% endstep %}

{% step %}
**Bringing a Component to the Top**

1. On the **Canvas**, select the component, which you want to bring to top.
2. Go to the **Layers Panel**, and then click the **Bring to Top** arrow. See the below image.

<figure><img src="../../../.gitbook/assets/image (3298).png" alt=""><figcaption></figcaption></figure>

The component is brought to the top.
{% endstep %}

{% step %}
**Moving a Component One Layer Up**

1. On the **Canvas**, select the component, which you want to bring to top.
2. Go to the **Layers Panel**, and then click the **Bring to Top** arrow.

<figure><img src="../../../.gitbook/assets/image (3281).png" alt=""><figcaption></figcaption></figure>
{% endstep %}

{% step %}
**Moving a Component One Layer Down**

1. On the **Canvas**, select the component, which you want to bring to top.
2. Go to the **Layers Panel**, and then click the **Move One Layer Down** arrow.

<figure><img src="../../../.gitbook/assets/image (3290).png" alt=""><figcaption></figcaption></figure>

> <mark style="color:red;">**Note:**</mark> You can also manually change the layer order by moving components up or down in the Layers panel.
>
> ![](<../../../.gitbook/assets/image (3293).png>)
{% endstep %}
{% endstepper %}
{% endtab %}

{% tab title="Managing Bookmarks" %}
**Overview**

In Dashboard design, bookmarks help to  save specific dashboard configurations so they can be preserved and reused later. They are particularly useful when working with complex dashboards containing multiple components.

**Procedure**

{% stepper %}
{% step %}
**Creating a Bookmark from the Layers Panel**

1. On the **Layers Panel**, click the select either **All Components** option or **Only Selected** option.

> <mark style="color:red;">**Note:**</mark> Selecting **All Components** option saves the configuration of all components currently present on the canvas, whereas selecting **Only Selected** option saves the configuration of only the selected components.&#x20;

2. Next, click the **Save as new bookmark** button.

<figure><img src="../../../.gitbook/assets/image (3283).png" alt=""><figcaption></figcaption></figure>

The bookmark name field is activated.

3. In the **Bookname** field, enter a **name** for the bookmark (For example, DB Bookmark 1), and then click the **Save** button.

<figure><img src="../../../.gitbook/assets/image (3284).png" alt=""><figcaption></figcaption></figure>
{% endstep %}

{% step %}
**Creating a Bookmark from the Bookmarks Panel**

1. On the **Top Menu,** click the **Bookmarks** button.

<figure><img src="../../../.gitbook/assets/image (3285).png" alt=""><figcaption></figcaption></figure>

The **Bookmarks** panel is displayed.

2. On the **Bookmarks** panel, click the **Add** button.

<figure><img src="../../../.gitbook/assets/image (3286).png" alt=""><figcaption></figcaption></figure>

The Bookmark Name field is displayed.

3. In the **Bookmark Name** field, enter a **name** for the bookmark, and then click outside of the field.

The bookmark is created.
{% endstep %}

{% step %}
**Creating a Bookmark for the Selected Components**

1. On the **Canvas**, select the required components.

Once selected, the Add for selected button is activated on the Bookmarks panel.

2. On the **Bookmarks** panel,click the **Add for selected** button.

<figure><img src="../../../.gitbook/assets/image (3287).png" alt=""><figcaption></figcaption></figure>

3. In the **Bookmark Name** field, enter a **name** for the bookmark, and then click outside of the field.

The bookmark is created for the selected components.
{% endstep %}

{% step %}
**Deleting a Bookmark**&#x20;

1. On the Bookmarks Panel, click the **Menu** (Three Dots) corresponding to the required bookmark.

The drop-down menu is displayed.

2. On the drop-down menu, click the **Delete** button.

<figure><img src="../../../.gitbook/assets/image (3288).png" alt=""><figcaption></figcaption></figure>

The **Delete** and **Keep** buttons are displayed next to the bookmark.

3. Click the **Delete** button.

> <mark style="color:red;">**Note:**</mark> If you want to retain the bookmark, then click the **Keep** button.

<figure><img src="../../../.gitbook/assets/image (3289).png" alt=""><figcaption></figcaption></figure>

The bookmark is deleted.
{% endstep %}
{% endstepper %}
{% endtab %}
{% endtabs %}

***

### Related Topics

* [**Creating Dashboard**](creating-dashboard.md)


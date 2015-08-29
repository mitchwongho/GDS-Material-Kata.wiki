# Introduction

`RecyclerView` and `CardView` are two widgets that were added in Android Lollipop 🍭to provide a more advance and flexible alternative to `ListView`.

[Reference](https://developer.android.com/training/material/lists-cards.html)

# Goal

The goal of this kata is to apply a `RecyclerView` to our main layout and add cards to that `RecyclerView`.
[[Source reference](https://github.com/mitchwongho/GDS-Material-Kata/tree/kata-03)]

# Exercise

We begin by adding a `RecyclerView` to `res/layout/activity_main.xml` between our header `Toolbar` and footer `Toolbar`:

    ...
    <!-- Header Toolbar -->
    ...
    <android.support.v7.widget.RecyclerView
        android:id="@+id/main_recyclerview"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:scrollbars="vertical"
        android:paddingTop="?attr/contentPaddingTop"
        android:paddingBottom="?attr/contentPaddingBottom"
        android:clipToPadding="false"
        app:layout_behavior="@string/appbar_scrolling_view_behavior"/>
    ...
    <!-- Footer Toolbar -->
    ...


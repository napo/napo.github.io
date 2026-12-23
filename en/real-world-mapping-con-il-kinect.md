---
layout: post
lang: en
title: "Real World Mapping with the Kinect"
date: "2011-01-26 13:26:58"
permalink: "/en/real-world-mapping-con-il-kinect/"
translation_of: "/real-world-mapping-con-il-kinect/"
ai_translated: true
original_url: "https://de.straba.us/real-world-mapping-con-il-kinect/"
render_with_liquid: false
image: "/assets/images/wordpress/2011/01/screen-shot-2011-01-20-at-10-19-09-pm1.png"
---

<a title="Martin Szarski" href="http://blog.decoratorpattern.com/author/hypermush/">Martin Szarski</a>, like many other people, has been thinking about possible uses of the Kinect outside gaming.
While many have focused on new ways of human-machine interaction, he went and looked at the function this device offers for extracting point clouds from the device.
Starting from the study of two projects:
<ul>
	<li>Kinect Camera - <a href="http://www.ros.org/wiki/kinect_camera"> http://www.ros.org/wiki/kinect_camera</a> by the <a href="http://www.ros.org">ROS.org</a> group, where the problem of determining the empirical calibration parameters for the depth camera compared to the real-world one is studied</li>
	<li>Kinect Calibration- <a href="http://nicolas.burrus.name/index.php/Research/KinectCalibration">http://nicolas.burrus.name/index.php/Research/KinectCalibration</a> by <a href="http://nicolas.burrus.name">Nicolas Burrus</a>, which instead offers a semi-automatic system for calibrating the Kinect depth sensor and the RGB output, mapping them to each other</li>
</ul>
<p style="text-align: left;">Martin gave life to KinectMapper - <a href="https://github.com/mszarski/KinectMapper">https://github.com/mszarski/KinectMapper</a>, a system for mapping point clouds of the real world in 3D using the Kinect and GPS.</p>
<p style="text-align: left;">The data is acquired in real time through the Kinect, georeferenced with a GPS (relying on an Android phone) and produces a coloured point cloud.
Martin says the project is still immature and presents itself as a proof-of-concept, but already this first screenshot produced of the inside of his home (in the centre you can see his raised hand) makes it clear that we are on the right track.</p>
<a href="/assets/images/wordpress/2011/01/screen-shot-2011-01-20-at-10-19-09-pm1.png"><img class="size-full wp-image-667 alignnone" title="screen-shot-2011-01-20-at-10-19-09-pm" src="/assets/images/wordpress/2011/01/screen-shot-2011-01-20-at-10-19-09-pm1.png" alt="" width="441" height="416" /></a>

Details on the project and further developments directly from his blog:
<a href="http://blog.decoratorpattern.com/2011/01/23/real-world-mapping-with-the-kinect/">http://blog.decoratorpattern.com/2011/01/23/real-world-mapping-with-the-kinect/</a>
<a href="http://blog.decoratorpattern.com/2011/01/25/kinect-projects-update/"></a>

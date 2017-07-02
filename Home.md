
# **irFFB**

irFFB was created to experiment with the 360 Hz telemetry data that was recently made available by iRacing. The original intent was to feed the 360 Hz steering column torque data to a FFB steering wheel so that we could examine what benefits a higher FFB sample rate might bring.

The standard iRacing FFB output provides samples at 60 Hz, which is arguably not fast enough to generate an accurate (or pleasant) feel at the wheel. This is particularly noticeable with 'Direct Drive' wheels that output higher torques and have lower response times than gear or belt-driven equivalents. The 360 Hz data available in telemetry provides a significantly smoother signal at the wheel and conveys detail that is absent from the standard 60 Hz output.

irFFB can also apply low-latency processing to the standard iRacing output to improve smoothness and feel without the latency associated with the 360 Hz data and add 'texture' to the feedback based on telemetry. 

Early versions of the app (< 1.3) include functionality that facilitates blind testing of different FFB types and a number of experimental FFB types that employ different forms of filtering and/or interpolation of the various data feeds we can acquire from iRacing.

In versions 1.3 and above, the blind testing functionality and some of the less useful experimental FFB types have been removed and the ability to mix in extra effects based on telemetry was added.

A guide to getting up and running is available in the [[Configuration|Configuration]] page.
There are answers to some FAQ at [[FAQ|FAQ]] and the FFB types available are described in the [[FFB types|FFB Types]] page.
If you're an iRacing member (which you presumably are!) there's a long thread that follows the early irFFB development [[here|http://members.iracing.com/jforum/posts/list/3511078.page]] and a more recent thread about irFFB 1.3.x [[here|http://members.iracing.com/jforum/posts/list/3552959.page]].
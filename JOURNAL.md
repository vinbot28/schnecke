---
title: "Neue Schnecke"
github: "schnecke"
description: "A high-speed, compact desktop printer"
created_at: "2026-12-20"
total_time: "8h"
---

# December 21, 2026: 12/20 Initial sketches, design thinking
<!-- fabricate:entry 7298 -->

## Planned out printer features
- 120mm Voron 0 bed (cheap ~$20!)
 - From printing robotics parts all season long, I don't need a big build plate. I just need a fast printer to rattle off quick test prints.
- AWD gantry (already have motors)
- Triple belted Z (why not?)
 - After talking with some people on Discord, I realized doing a simple belt loop would be insufficient...motors are generators and the bed will fall after power down. Magic smoke. Thus I shall be using a block and tackle system that keeps the bed in place. There's a couple options for tensioning (in drawings) but they're the same profile so I'll figure that out when I get there.

I also spent a lot of time in modded V0 CADs. https://3dprintersforants.com/
Next step is mocking up all the components in CAD to see that everything fits and the belt runs.

I'm still deciding on top or side mounted Y rails though. Compactness or Max speed?????

![](https://fabricate.hackclub-assets.com/3ad6b7d8f8ce3ee0ee771741a186ca1fad2f2dbccc2e06ea66b314bbc97ba21b/image-jpeg/IMG_9351.JPG)

**Total time spent: 1h 30m**

# December 27, 2026: Layout assembly, other printer inspiration research
<!-- fabricate:entry 8028 -->

Now that I know what I want to do...I started figuring out how everything was going to go together. This time around, I'm going to try have a rough 3d assembly of the important stuff, and THEN create a mastersketch afterwards. 

I also did more research on other "small" printers, namely the Monolith 0 (which is absolutely insane btw) and Virtu E3. Z setup was sort of inspired by the Virtu, and the M0's x gantry also inspired mine (although I will be using a 12mm alu tube). The monolith team had so many blog articles haha.

What did I learn though? Top mounted rail kinda sucks for high speed. You want your belts to be pulling inline with the rail carriage block...and that's not viable without side-mounted rails. I'm willing to make this compromise since an extra centimeter or two won't really hurt...I'd rather be limited in other areas. Thus the gantry will have to be closer to the Monolith, rather than the V0 or Virtu. 

Another thing. 3030 extrusion is MASSIVE. I see why 2020 or even 1515 is common...but the rigidity is genuinely insane on 3030s. It'll take a lot more planning to keep these bigger gantry and AB motor mounts compact enough but still rigid. I'm going to design these parts to be 3dp, but with a CNC milled alternative in mind. 

Looking at some Voron 0 builds (e.g. 24/7 printing on YT), it appears the cantilever bed design  is giving issues. Good for me, as it now  seems less of an overkill to be doing a heavy bed assembly + triple Z. No compromises. 

![](https://fabricate.hackclub-assets.com/45adb4d5d1e0a15192f5b3763affac958cc2b712d50000bbe28dd673016c80c3/image-png/Assembly%201%20%2812%29.png)
- Initial concept. Cube-ish frame, nothing too complicated
- Struggled to stick to commonly available extrusion sizes (50mm increments)
- Mounting back Z rail was also going to be weird. I didn't want insane cantilevers so this design needed much adjusting to provide a Z rail mount.
- Since i'm running block and tackle, the z motors will have to face the way they're facing roughly

![](https://fabricate.hackclub-assets.com/a876560fc443ae084a5dd313260209fa1c42cf80a842e6b9b53283f1bcb433d1/image-png/Assembly%201%20%2813%29.png)
- current branched version. I'll have to deal with merging the two versions in Onshape but it shouldn't be too bad.
- Virtu e3 style of mounting Z rail to an alu plate. Printer isn't that big so I think a plate should be good. I can also do 3dp supports connecting it to the 2020 bridge at the  back?
- Biggest change here is redoing the extrusions so the printer's slightly wider than 200mm from inner to inner. The horizontal  extrusions (200 -> 250mm) are now over/under the verticals (you can see the difference in pics). Gives me more space to work with but connecting extrusions together is  going to be a little more  finicky?
- Z motors are slightly more solid with more mounting surfaces around them
- Electronics can go behind the printer, maybe also under for some smaller things?
- I'll definitely do a tophat that hinges down, but that's probably not going to happen before Jan 31. Not that important anyway. 


Future steps...?
- XY Joints. I milled those on my other printer, but I don't have the time or monetary budget right now to do that. I really want to do bent sheet metal, as the XY joints are basically a U. It'll also need to be crazy compact because there's really not much space. 
- importing electronics. I want to cad in all the details so I don't mess  up on wiring like I do in robotics
- Finalize motor, rail, and bed placement. yeah.

Oh yeah FRC shaper also released yesterday so I figured out how to do a timelapse of some edits I did today. Hopefully it looks good at the end with the full timelapse? I started this one midway but I'll definitely set it up for the true final assembly so that'll be cool.

![](https://fabricate.hackclub-assets.com/3c892efbf7b0f7d4e890fca11498eeadfaf0fe5e02198e6aa0a80e30c3305d33/video-mp4/Assembly_1-spin-timelapse%20%281%29.mp4)

**Total time spent: 5h**

# December 27, 2026 (entry 2): Major frame and layout changes, Z research
<!-- fabricate:entry 8145 -->

Well...I've redone the frame a bit more. I completely neglected the clearance for the toolhead. Monolith 0 and the Annex K3 gets away with tiny drive pulley assemblies because their motors are mounted reaaaally high with loooooong shafts. 80mm. Mine are 46.

Anyway that means I'll have to lengthen the frame, and at that point, I might as well make the frame more "normal" and boxy. I think I'll try use angle brackets this time around to connect extrusion together. Definitely keeping alu plate corners if possible though--I don't exactly want to deal with blind joints, especially on 3030s.

![](https://fabricate.hackclub-assets.com/10596f72907963e3982823e383e7941f3986c05a1119a9b92b19f6eac5eaf3c0/image-png/main%20%281%29.png)

This also means I can't do belt tensioning on the toolhead carriage without making it really clunky. I kind of want to move the motor to do tensioning...? 

The other thing is the z axis stuff. I'm definitely sticking with belt since that's infinitely cooler than leadscrews, and I won't have to deal with wonky bent leadscrews. I'm kinda hesitant to stick to the block and tackle though. The K3 Z is tempting...but I'd use a smaller ratio. IT packages the motor "into" the extrusions if that makes sense since I really don't exactly need the reduction. 
- I also tried looking into figuring out if the bed would fall...turns out that value is detent torque, but it appears stepperonline doesn't publish that. With AI's help, it did tell me that a 20 tooth simple belt run is on the cusp for a 1kg bed setup. It estimated a 42Ncm motor's detent torque to be ~4-6% so that's  about 17-25 mNm. Each motor should be lifting about 21mNm so yeah that's kind of on the edge. I'll be better off doing a reduction anyway (another cool factor too) and making the bed heavy for lower resonances

**Total time spent: 1h 30m**

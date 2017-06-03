A short, shallow and somewhat incomplete comparison to other similar tools.

### [wrk](https://github.com/wg/wrk)/[wrk2](https://github.com/giltene/wrk2)

Excellent tool and strong competitor indeed.
Pros:
* Both have excellent performance. In my tests(on my machine OFC) both were 1.5-2x times faster;
* Both support scripting in Lua;
* Also, I should probably note that you can limit RPS with wrk2.

Cons:
* AFAIK, you can't build none of those on Windows(feel free to correct me).

### [vegeta](https://github.com/tsenart/vegeta)

Haven't used this one too much.
Pros:
* Really good and thorough README;
* Huuuge list of options and modes(maybe this is what OVER 9000 about, huh?).

Cons:
* I'm afraid the allocation rate on high RPS is so high you can't complete even a run for 1m requests with 50k RPS(I wasn't able to do so on my machine);
I would also like to point out that, maybe, the number of options is way too big. For now, I aim for a much simpler tool/functionality.

### [hey](https://github.com/rakyll/hey)(previously known as *boom*)

Pros:
* Has a fair set of options to choose from.

Cons:
* Allocates memory proportional to number of request. In other words you can't fire some crazy amount of requests(if you really need to) and GC may have negative impact on performance;
* Throughput in my tests was generally lower. From 1x to 2x, but in some cases boom was faster(maybe, I'll investigate on this one in the future).

Also, I should probably point out that my tool needs some polishing and has fewer options than competitors.

To sum things up, I'll list goals that this project has and what I want my tool to be:
* Simple too use, but not too simple;
* Fast;
* Reliable;
* hassle-free building on Windows.
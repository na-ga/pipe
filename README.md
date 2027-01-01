[![OpenSSF Best Practices](https://www.bestpractices.dev/projects/7489/badge)](https://www.bestpractices.dev/projects/7489)
[![Build](https://github.com/pipe-cd/pipecd/actions/workflows/build.yaml/badge.svg)](https://github.com/pipe-cd/pipecd/actions/workflows/build.yaml)
[![Test](https://github.com/pipe-cd/pipecd/actions/workflows/test.yaml/badge.svg)](https://github.com/pipe-cd/pipecd/actions/workflows/test.yaml)
[![Go Report Card](https://goreportcard.com/badge/github.com/pipe-cd/pipecd)](https://goreportcard.com/report/github.com/pipe-cd/pipecd)
[![codecov](https://codecov.io/gh/pipe-cd/pipecd/branch/master/graph/badge.svg)](https://codecov.io/gh/pipe-cd/pipecd)
[![Release](https://img.shields.io/github/v/release/pipe-cd/pipecd?label=Release)](https://github.com/pipe-cd/pipecd/releases/latest)
[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](/LICENSE)
[![Documentation](https://img.shields.io/badge/Documentation-pipecd-informational.svg)](https://pipecd.dev/docs/)
[![Slack](https://img.shields.io/badge/Slack-%23pipecd-informational.svg)](https://app.slack.com/client/T08PSQ7BQ/C01B27F9T0X)
[![Twitter](https://img.shields.io/twitter/url/https/twitter.com/pipecd_dev.svg?style=social&label=Follow%20%40pipecd_dev)](https://twitter.com/pipecd_dev)

<p align="center">
  <img src="https://github.com/pipe-cd/pipecd/blob/master/docs/static/images/logo.png" width="180"/>
</p>

<p align="center">
  A GitOps style continuous delivery platform that provides consistent deployment and operations experience for any applications
  <br/>
  <a href="https://pipecd.dev"><strong>Explore PipeCD docs »</strong></a>
  <a href="https://play.pipecd.dev?project=play"><strong>Play with live demo »</strong></a>
</p>

#

![](https://github.com/pipe-cd/pipecd/blob/master/docs/static/images/rolled-back-deployment.png)

### Overview

PipeCD provides __a unified continuous delivery solution for multiple application kinds on multi-cloud__ that empowers engineers to deploy faster with more confidence, a GitOps tool that enables doing deployment operations by pull request on Git.

![](https://github.com/pipe-cd/pipecd/blob/master/docs/static/images/pipecd-explanation.png)

#

### Why PipeCD?

- Simple, unified and easy to use but powerful pipeline definition to construct your deployment
- Same deployment interface to deploy applications of any platform, including Kubernetes, Terraform, GCP Cloud Run, AWS Lambda, AWS ECS
- No CRD or applications' manifest changes are required; Only need a pipeline definition along with your application manifests
- No deployment credentials are exposed or required outside the application cluster
- Built-in deployment analysis as part of the deployment pipeline to measure impact based on metrics, logs, emitted requests
- Easy to interact with any CI; The CI tests and builds artifacts, PipeCD takes the rest
- Insights show metrics like lead time, deployment frequency, MTTR and change failure rate to measure delivery performance
- Designed to manage thousands of cross-platform applications in multi-cloud for company scale but also work well for small projects

And many more, please explore in [docs](https://pipecd.dev/docs).

#

### Getting Started

- The [quickstart guide](https://pipecd.dev/docs/quickstart/) shows how to set up PipeCD components and deploy a hello-world application with PipeCD for testing purposes.
- The [tutorial](https://github.com/pipe-cd/tutorial) shows how to run PipeCD locally for introduction.
- The [installation guide](https://pipecd.dev/docs/installation/) explains and helps set up PipeCD for your real-life use environment.

#

### Community and development

- Check out the [PipeCD website](https://pipecd.dev) for the complete documentation and helpful links.
- Join our [Slack workspace](https://cloud-native.slack.com/archives/C01B27F9T0X) to get help and to discuss features.
- Tweet [@pipecd_dev](https://twitter.com/pipecd_dev) on Twitter/X.
- Create Github [Issues](https://github.com/pipe-cd/pipecd/issues) or [Discussions](https://github.com/pipe-cd/pipecd/discussions/) to report bugs or request features.
- Join our upcoming PipeCD Development and Community Meeting where we share the latest project news, demos, answer questions, and triage issues ([meeting access and agenda](https://bit.ly/pipecd-mtg-notes)).

Participation in PipeCD project is governed by the CNCF [Code of Conduct](CODE_OF_CONDUCT.md).

#

### Contributing

We'd love you to join us! Please see the [Contributing docs](CONTRIBUTING.md) to get started.

#

### Adopters

You can find a list of publicly recognized users of the PipeCD in the [ADOPTERS.md](ADOPTERS.md) file. We strongly encourage all PipeCD users to add their names to this list, as we love to see the community's growing success!

#

### Thanks to the contributors of PipeCD!

<a href="https://github.com/nghialv"><img src="https://avatars.githubusercontent.com/u/1751755?v=4" title="nghialv" width="80" height="80"></a>
<a href="https://github.com/khanhtc1202"><img src="https://avatars.githubusercontent.com/u/32532742?v=4" title="khanhtc1202" width="80" height="80"></a>
<a href="https://github.com/nakabonne"><img src="https://avatars.githubusercontent.com/u/19730728?v=4" title="nakabonne" width="80" height="80"></a>
<a href="https://github.com/cakecatz"><img src="https://avatars.githubusercontent.com/u/6136383?v=4" title="cakecatz" width="80" height="80"></a>
<a href="https://github.com/apps/dependabot"><img src="https://avatars.githubusercontent.com/in/29110?v=4" title="dependabot[bot]" width="80" height="80"></a>
<a href="https://github.com/Warashi"><img src="https://avatars.githubusercontent.com/u/3600530?v=4" title="Warashi" width="80" height="80"></a>
<a href="https://github.com/knanao"><img src="https://avatars.githubusercontent.com/u/50069775?v=4" title="knanao" width="80" height="80"></a>
<a href="https://github.com/t-kikuc"><img src="https://avatars.githubusercontent.com/u/97105818?v=4" title="t-kikuc" width="80" height="80"></a>
<a href="https://github.com/ffjlabo"><img src="https://avatars.githubusercontent.com/u/40124947?v=4" title="ffjlabo" width="80" height="80"></a>
<a href="https://github.com/mohammedfirdouss"><img src="https://avatars.githubusercontent.com/u/124298708?v=4" title="mohammedfirdouss" width="80" height="80"></a>
<a href="https://github.com/kentakozuka"><img src="https://avatars.githubusercontent.com/u/16733673?v=4" title="kentakozuka" width="80" height="80"></a>
<a href="https://github.com/rahulshendre"><img src="https://avatars.githubusercontent.com/u/144231863?v=4" title="rahulshendre" width="80" height="80"></a>
<a href="https://github.com/stormcat24"><img src="https://avatars.githubusercontent.com/u/919840?v=4" title="stormcat24" width="80" height="80"></a>
<a href="https://github.com/hongky-1994"><img src="https://avatars.githubusercontent.com/u/57948086?v=4" title="hongky-1994" width="80" height="80"></a>
<a href="https://github.com/caniszczyk"><img src="https://avatars.githubusercontent.com/u/63777?v=4" title="caniszczyk" width="80" height="80"></a>
<a href="https://github.com/Hosshii"><img src="https://avatars.githubusercontent.com/u/49914427?v=4" title="Hosshii" width="80" height="80"></a>
<a href="https://github.com/funera1"><img src="https://avatars.githubusercontent.com/u/60760935?v=4" title="funera1" width="80" height="80"></a>
<a href="https://github.com/armistcxy"><img src="https://avatars.githubusercontent.com/u/99264715?v=4" title="armistcxy" width="80" height="80"></a>
<a href="https://github.com/eeshaanSA"><img src="https://avatars.githubusercontent.com/u/100678386?v=4" title="eeshaanSA" width="80" height="80"></a>
<a href="https://github.com/sanposhiho"><img src="https://avatars.githubusercontent.com/u/44139130?v=4" title="sanposhiho" width="80" height="80"></a>
<a href="https://github.com/Okabe-Junya"><img src="https://avatars.githubusercontent.com/u/86868255?v=4" title="Okabe-Junya" width="80" height="80"></a>
<a href="https://github.com/Szarny"><img src="https://avatars.githubusercontent.com/u/26561120?v=4" title="Szarny" width="80" height="80"></a>
<a href="https://github.com/sivchari"><img src="https://avatars.githubusercontent.com/u/55221074?v=4" title="sivchari" width="80" height="80"></a>
<a href="https://github.com/Ayushmore1214"><img src="https://avatars.githubusercontent.com/u/194600182?v=4" title="Ayushmore1214" width="80" height="80"></a>
<a href="https://github.com/kevin-namba"><img src="https://avatars.githubusercontent.com/u/68955641?v=4" title="kevin-namba" width="80" height="80"></a>
<a href="https://github.com/hungran"><img src="https://avatars.githubusercontent.com/u/26101787?v=4" title="hungran" width="80" height="80"></a>
<a href="https://github.com/niladrix719"><img src="https://avatars.githubusercontent.com/u/91966855?v=4" title="niladrix719" width="80" height="80"></a>
<a href="https://github.com/harshitghagre"><img src="https://avatars.githubusercontent.com/u/117425012?v=4" title="harshitghagre" width="80" height="80"></a>
<a href="https://github.com/kurochan"><img src="https://avatars.githubusercontent.com/u/591247?v=4" title="kurochan" width="80" height="80"></a>
<a href="https://github.com/TaKO8Ki"><img src="https://avatars.githubusercontent.com/u/41065217?v=4" title="TaKO8Ki" width="80" height="80"></a>
<a href="https://github.com/vikash7485"><img src="https://avatars.githubusercontent.com/u/236372001?v=4" title="vikash7485" width="80" height="80"></a>
<a href="https://github.com/golemiso"><img src="https://avatars.githubusercontent.com/u/3282656?v=4" title="golemiso" width="80" height="80"></a>
<a href="https://github.com/Yashagarwal9798"><img src="https://avatars.githubusercontent.com/u/144056431?v=4" title="Yashagarwal9798" width="80" height="80"></a>
<a href="https://github.com/chaspy"><img src="https://avatars.githubusercontent.com/u/10370988?v=4" title="chaspy" width="80" height="80"></a>
<a href="https://github.com/itsnjstyle27"><img src="https://avatars.githubusercontent.com/u/231518665?v=4" title="itsnjstyle27" width="80" height="80"></a>
<a href="https://github.com/gkuga"><img src="https://avatars.githubusercontent.com/u/33643470?v=4" title="gkuga" width="80" height="80"></a>
<a href="https://github.com/harshrajdebug"><img src="https://avatars.githubusercontent.com/u/218219077?v=4" title="harshrajdebug" width="80" height="80"></a>
<a href="https://github.com/hiep-tk"><img src="https://avatars.githubusercontent.com/u/207966362?v=4" title="hiep-tk" width="80" height="80"></a>
<a href="https://github.com/nnnkkk7"><img src="https://avatars.githubusercontent.com/u/68233204?v=4" title="nnnkkk7" width="80" height="80"></a>
<a href="https://github.com/harshalsp07"><img src="https://avatars.githubusercontent.com/u/222931229?v=4" title="harshalsp07" width="80" height="80"></a>
<a href="https://github.com/karamaru-alpha"><img src="https://avatars.githubusercontent.com/u/38310693?v=4" title="karamaru-alpha" width="80" height="80"></a>
<a href="https://github.com/ouchi2501"><img src="https://avatars.githubusercontent.com/u/11391317?v=4" title="ouchi2501" width="80" height="80"></a>
<a href="https://github.com/ponkio-o"><img src="https://avatars.githubusercontent.com/u/29038315?v=4" title="ponkio-o" width="80" height="80"></a>
<a href="https://github.com/vanshika2720"><img src="https://avatars.githubusercontent.com/u/215134072?v=4" title="vanshika2720" width="80" height="80"></a>
<a href="https://github.com/TonkyH"><img src="https://avatars.githubusercontent.com/u/50762864?v=4" title="TonkyH" width="80" height="80"></a>
<a href="https://github.com/Norway-02"><img src="https://avatars.githubusercontent.com/u/218440041?v=4" title="Norway-02" width="80" height="80"></a>
<a href="https://github.com/Ahmad-Faraj"><img src="https://avatars.githubusercontent.com/u/148560615?v=4" title="Ahmad-Faraj" width="80" height="80"></a>
<a href="https://github.com/Atharva-Ramawat"><img src="https://avatars.githubusercontent.com/u/175246404?v=4" title="Atharva-Ramawat" width="80" height="80"></a>
<a href="https://github.com/dgannon991"><img src="https://avatars.githubusercontent.com/u/19214156?v=4" title="dgannon991" width="80" height="80"></a>
<a href="https://github.com/antedotee"><img src="https://avatars.githubusercontent.com/u/151192805?v=4" title="antedotee" width="80" height="80"></a>
<a href="https://github.com/shivansh-gohem"><img src="https://avatars.githubusercontent.com/u/179620599?v=4" title="shivansh-gohem" width="80" height="80"></a>
<a href="https://github.com/srinivasr"><img src="https://avatars.githubusercontent.com/u/148582479?v=4" title="srinivasr" width="80" height="80"></a>
<a href="https://github.com/tnqv"><img src="https://avatars.githubusercontent.com/u/23372024?v=4" title="tnqv" width="80" height="80"></a>
<a href="https://github.com/Vishakha7-Kumari"><img src="https://avatars.githubusercontent.com/u/198381752?v=4" title="Vishakha7-Kumari" width="80" height="80"></a>
<a href="https://github.com/rawadhossain"><img src="https://avatars.githubusercontent.com/u/151036956?v=4" title="rawadhossain" width="80" height="80"></a>
<a href="https://github.com/na-ga"><img src="https://avatars.githubusercontent.com/u/537006?v=4" title="na-ga" width="80" height="80"></a>
<a href="https://github.com/linhdangduy"><img src="https://avatars.githubusercontent.com/u/9018303?v=4" title="linhdangduy" width="80" height="80"></a>
<a href="https://github.com/ObaidAbdullah16"><img src="https://avatars.githubusercontent.com/u/137887134?v=4" title="ObaidAbdullah16" width="80" height="80"></a>
<a href="https://github.com/kumo-rn5s"><img src="https://avatars.githubusercontent.com/u/35224826?v=4" title="kumo-rn5s" width="80" height="80"></a>
<a href="https://github.com/thisisvaishnav"><img src="https://avatars.githubusercontent.com/u/206579146?v=4" title="thisisvaishnav" width="80" height="80"></a>
<a href="https://github.com/JohnTitor"><img src="https://avatars.githubusercontent.com/u/25030997?v=4" title="JohnTitor" width="80" height="80"></a>
<a href="https://github.com/seipan"><img src="https://avatars.githubusercontent.com/u/88176012?v=4" title="seipan" width="80" height="80"></a>
<a href="https://github.com/vipulpandey21"><img src="https://avatars.githubusercontent.com/u/157928251?v=4" title="vipulpandey21" width="80" height="80"></a>
<a href="https://github.com/anhpnv"><img src="https://avatars.githubusercontent.com/u/40441000?v=4" title="anhpnv" width="80" height="80"></a>
<a href="https://github.com/arabian9ts"><img src="https://avatars.githubusercontent.com/u/24448137?v=4" title="arabian9ts" width="80" height="80"></a>
<a href="https://github.com/sagnik3788"><img src="https://avatars.githubusercontent.com/u/116512372?v=4" title="sagnik3788" width="80" height="80"></a>
<a href="https://github.com/nthapa000"><img src="https://avatars.githubusercontent.com/u/154086515?v=4" title="nthapa000" width="80" height="80"></a>
<a href="https://github.com/kanata2"><img src="https://avatars.githubusercontent.com/u/7460883?v=4" title="kanata2" width="80" height="80"></a>
<a href="https://github.com/TakumaKurosawa"><img src="https://avatars.githubusercontent.com/u/39955827?v=4" title="TakumaKurosawa" width="80" height="80"></a>
<a href="https://github.com/HoangNguyen689"><img src="https://avatars.githubusercontent.com/u/40779936?v=4" title="HoangNguyen689" width="80" height="80"></a>
<a href="https://github.com/atpugtihsrah"><img src="https://avatars.githubusercontent.com/u/105965263?v=4" title="atpugtihsrah" width="80" height="80"></a>
<a href="https://github.com/khanhtc3010"><img src="https://avatars.githubusercontent.com/u/9603918?v=4" title="khanhtc3010" width="80" height="80"></a>
<a href="https://github.com/bhavishyajain545"><img src="https://avatars.githubusercontent.com/u/65864699?v=4" title="bhavishyajain545" width="80" height="80"></a>
<a href="https://github.com/apps/copilot-swe-agent"><img src="https://avatars.githubusercontent.com/in/1143301?v=4" title="Copilot" width="80" height="80"></a>
<a href="https://github.com/riahtgl"><img src="https://avatars.githubusercontent.com/u/163393521?v=4" title="riahtgl" width="80" height="80"></a>
<a href="https://github.com/theycallmeaabie"><img src="https://avatars.githubusercontent.com/u/236819926?v=4" title="theycallmeaabie" width="80" height="80"></a>
<a href="https://github.com/rishabh998186"><img src="https://avatars.githubusercontent.com/u/186367965?v=4" title="rishabh998186" width="80" height="80"></a>
<a href="https://github.com/seitarof"><img src="https://avatars.githubusercontent.com/u/51070449?v=4" title="seitarof" width="80" height="80"></a>
<a href="https://github.com/vedantlavale"><img src="https://avatars.githubusercontent.com/u/145031740?v=4" title="vedantlavale" width="80" height="80"></a>
<a href="https://github.com/bhumikadangayach"><img src="https://avatars.githubusercontent.com/u/139267865?v=4" title="bhumikadangayach" width="80" height="80"></a>
<a href="https://github.com/gotyoooo"><img src="https://avatars.githubusercontent.com/u/6133219?v=4" title="gotyoooo" width="80" height="80"></a>
<a href="https://github.com/Exzrgs"><img src="https://avatars.githubusercontent.com/u/140805585?v=4" title="Exzrgs" width="80" height="80"></a>
<a href="https://github.com/ShotaKitazawa"><img src="https://avatars.githubusercontent.com/u/19530785?v=4" title="ShotaKitazawa" width="80" height="80"></a>
<a href="https://github.com/naonao2323"><img src="https://avatars.githubusercontent.com/u/74669884?v=4" title="naonao2323" width="80" height="80"></a>
<a href="https://github.com/tennashi"><img src="https://avatars.githubusercontent.com/u/10219626?v=4" title="tennashi" width="80" height="80"></a>
<a href="https://github.com/veyron-kairo"><img src="https://avatars.githubusercontent.com/u/198173519?v=4" title="veyron-kairo" width="80" height="80"></a>
<a href="https://github.com/SinghAman21"><img src="https://avatars.githubusercontent.com/u/155352431?v=4" title="SinghAman21" width="80" height="80"></a>
<a href="https://github.com/clubanderson"><img src="https://avatars.githubusercontent.com/u/407614?v=4" title="clubanderson" width="80" height="80"></a>
<a href="https://github.com/anubhavsingh2106"><img src="https://avatars.githubusercontent.com/u/187114330?v=4" title="anubhavsingh2106" width="80" height="80"></a>
<a href="https://github.com/dvcanton"><img src="https://avatars.githubusercontent.com/u/16144108?v=4" title="dvcanton" width="80" height="80"></a>
<a href="https://github.com/DevanshXerc90"><img src="https://avatars.githubusercontent.com/u/176154157?v=4" title="DevanshXerc90" width="80" height="80"></a>
<a href="https://github.com/Dhirenderchoudhary"><img src="https://avatars.githubusercontent.com/u/200262251?v=4" title="Dhirenderchoudhary" width="80" height="80"></a>
<a href="https://github.com/JbravoI"><img src="https://avatars.githubusercontent.com/u/93510458?v=4" title="JbravoI" width="80" height="80"></a>
<a href="https://github.com/Goyamjain06"><img src="https://avatars.githubusercontent.com/u/186475876?v=4" title="Goyamjain06" width="80" height="80"></a>
<a href="https://github.com/Hrushikesh-ramilla"><img src="https://avatars.githubusercontent.com/u/184500519?v=4" title="Hrushikesh-ramilla" width="80" height="80"></a>
<a href="https://github.com/p0tr3c"><img src="https://avatars.githubusercontent.com/u/12850042?v=4" title="p0tr3c" width="80" height="80"></a>
<a href="https://github.com/minhquang4334"><img src="https://avatars.githubusercontent.com/u/22545967?v=4" title="minhquang4334" width="80" height="80"></a>
<a href="https://github.com/PranjalManhgaye"><img src="https://avatars.githubusercontent.com/u/216180317?v=4" title="PranjalManhgaye" width="80" height="80"></a>
<a href="https://github.com/BIwashi"><img src="https://avatars.githubusercontent.com/u/49979368?v=4" title="BIwashi" width="80" height="80"></a>

#

**We are a [Cloud Native Computing Foundation](https://cncf.io/) sandbox project.**

<img src="https://www.cncf.io/wp-content/uploads/2022/07/cncf-color-bg.svg" width=300 />

The Linux Foundation® (TLF) has registered trademarks and uses trademarks. For a list of TLF trademarks, see [Trademark Usage](https://www.linuxfoundation.org/trademark-usage/).


## License
[![FOSSA Status](https://app.fossa.com/api/projects/git%2Bgithub.com%2Fpipe-cd%2Fpipecd.svg?type=large)](https://app.fossa.com/projects/git%2Bgithub.com%2Fpipe-cd%2Fpipecd?ref=badge_large)

# Software Requirements Specification<br>for<br>Advanced Stock Decision-making tool
<br><br>

<small>Prepared by:<br></small>
<small>Tanzim Farhan -2111031042 <br>Farzana Sadia Rahman -2022456042<br>
Tasnova Tabassum Apsara -2011446642<br> Khandaker Menon Zaman Pranto -2011044042</small>

<br>
<br>
North South University<br>
Software Engineering (CSE - 327)

<br>
<br>
<small>20 August 2023</small>




<h1 class="c35 c47"><span class="c61 c54">Introduction</span></h1>
    <p class="c0"><span class="c13"></span></p>
    <p class="c35"><span class="c87">Stockify is a cutting-edge web application that uses machine learning and deep
            learning techniques to provide stock traders with increased tools for making informed investing decisions.
            It allows for real-time stock price tracking, timely stock notifications, and sophisticated portfolio
            management tools. Stockify forecasts stock prices using deep learning, allowing traders to identify ideal
            purchasing periods and conduct trades based on demand-driven predictions. The tool also effortlessly
            retrieves real-time data, guaranteeing that traders are constantly equipped with the most up-to-date market
            knowledge to properly manage their investment strategy.</span></p>
    <p class="c55 c20"><span class="c25"></span></p>
    <p class="c35" id="h.3znysh7"><span class="c31">1.1 </span><span class="c5">Purpose</span></p>
    <p class="c35" id="h.xctp8w970nev"><span class="c6">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span></p>
    <p class="c35" id="h.865v0pg40yne"><span class="c32">In the ever-evolving financial market, the need for accurate
            and timely analysis is paramount.The Stockify web application is designed with the primary aim of catering
            to this demand, making the trading experience not only efficient but also user-friendly.It enables traders
            to make more educated selections and profit on hot stocks by facilitating deeper financial evaluations.
            Furthermore, the program features a slick UI that emphasizes an AI-driven approach, allowing users to simply
            browse and comprehend complicated stock information. In essence, Stockify bridges the gap between old
            trading methods and the future, presenting traders to an enhanced learning curve in the stock market.</span>
    </p>
    <p class="c0" id="h.4qmj4vidb9f5"><span class="c23"></span></p>
    <p class="c9" id="h.tyjcwt"><span class="c31">1.2 </span><a id="id.2et92p0"></a><span class="c5">Intended
            Audience</span></p>
    <ul class="c3 lst-kix_list_3-0 start">
        <li class="c9 c15 li-bullet-2" id="h.hvcwech11i2g"><span class="c23">Developers</span></li>
        <li class="c9 c15 li-bullet-3" id="h.8j94idpovasi"><span class="c23">Project Managers</span></li>
        <li class="c9 c15 li-bullet-4" id="h.nilfylgcimp2"><span class="c23">Financial Analysts and Traders</span></li>
        <li class="c9 c15 li-bullet-4" id="h.u5b2uniac72"><span class="c23">Business Stakeholders</span></li>
    </ul>
    <p class="c9 c20" id="h.c2zvqml4vv3s"><span class="c23"></span></p>
    <p class="c35" id="h.1t3h5sf"><span class="c31">1.3 </span><a id="id.3dy6vkm"></a><span class="c5">Intended
            Use</span></p>
    <p class="c0 c41" id="h.kwk3opkgrvu"><span class="c5"></span></p>
    <ul class="c3 lst-kix_bsltgivq88bb-0 start">
        <li class="c35 c15 li-bullet-4" id="h.1449wa7pnkkk"><span class="c54 c77 c91">Developers: </span></li>
    </ul>
    <p class="c35 c49" id="h.ye5i4vtrl0w"><span class="c23">Developers can use this SRS to get a clear understanding of
            the technical requirements, including the machine learning models, algorithms, and data processing
            procedures that will be implemented.</span></p>
    <p class="c0 c49" id="h.vip90yvabs4"><span class="c23"></span></p>
    <ul class="c3 lst-kix_bsltgivq88bb-0">
        <li class="c35 c15 li-bullet-3" id="h.nt1v2yhtx42z"><span class="c79">Project Managers:</span><span
                class="c23">&nbsp;</span></li>
    </ul>
    <p class="c35 c49" id="h.1t03fibqjg9h"><span class="c23">Managers will use the SRS to define project scope, allocate
            resources, and track progress based on the outlined requirements.</span></p>
    <p class="c0 c49" id="h.ooatirraihqr"><span class="c23"></span></p>
    <ul class="c3 lst-kix_bsltgivq88bb-0">
        <li class="c35 c15 li-bullet-2" id="h.er83e33ypfhd"><span class="c2">Financial Analysts and Traders: </span>
        </li>
    </ul>
    <p class="c35 c49" id="h.g3ammf44najl"><span class="c23">Financial Analysts and Traders will be interested in
            understanding how our system&#39;s predictions will be generated and how accurate they are likely to
            be.</span></p>
    <p class="c0" id="h.k2kv7u8qyan3"><span class="c23"></span></p>
    <ul class="c3 lst-kix_bsltgivq88bb-0">
        <li class="c35 c15 li-bullet-3" id="h.w4rzq0jdbt6e"><span class="c2">Business Stakeholders:</span></li>
    </ul>
    <p class="c35 c49" id="h.d1doh22xdmak"><span class="c23">Business Stakeholders need to understand how the project
            aligns with business objectives and how the predictions can be utilized to enhance decision-making.</span>
    </p>
    <p class="c9" id="h.2s8eyo1"><span class="c31">1.4 </span><a id="id.4d34og8"></a><span class="c5">Product
            Scope</span></p>
    <p class="c9 c41" id="h.ebc82kqg1xhh"><span class="c23">Our project focuses on the development of a web-based
            application for the prediction of stock prices to help investors understand where they want to invest their
            money on. The platform will provide users with real-time predictions and insights into stock price
            movements.</span></p>
    <p class="c9 c41" id="h.z8s3wzz8gxue"><span class="c77">Benefits of this web application:</span></p>
    <ol class="c3 lst-kix_84hb93chcnbm-0 start" start="1">
        <li class="c9 c15 li-bullet-4" id="h.tyeolhnuqibd"><span class="c23">Users can search about any stock to see
                their current state</span></li>
        <li class="c9 c15 li-bullet-4" id="h.j32hlm8znnlg"><span class="c23">Users can get accurate predictions about
                their preferred stock</span></li>
        <li class="c9 c15 li-bullet-4" id="h.u0ewbc795u0v"><span class="c23">Users can easily take decisions based on
                the predicted prices of their desired stocks.</span></li>
        <li class="c9 c15 li-bullet-2" id="h.tftft3nmvlvy"><span class="c23">Platform will present historical data
                trends and visualizations, enabling users to base their decisions on concrete data rather than gut
                feelings or speculations.</span></li>
        <li class="c9 c15 li-bullet-4" id="h.vcfjqko8sb5l"><span class="c23">User profiles enable personalized
                experiences. Users can customize their preferences, track specific stocks, and receive predictions
                relevant to their interests.</span></li>
        <li class="c9 c15 li-bullet-3" id="h.2hwk1ritubyz"><span class="c23">The user-friendly interface ensures that
                users, regardless of their technical expertise, can easily interact with the platform, access
                predictions, and interpret data.</span></li>
        <li class="c9 c15 li-bullet-3" id="h.x3gjwg4mtgjx"><span class="c23">Accurate predictions increase the potential
                for profitable trades, leading to higher returns on investments.</span></li>
    </ol>
    <p class="c9 c20" id="h.nnx5w3mtiwaf"><span class="c23"></span></p>
    <p class="c35 c41" id="h.9p5sosxax722"><span class="c23">The web application&#39;s objectives are to:</span></p>
    <p class="c20 c39" id="h.ockvmp9g3cqt"><span class="c23"></span></p>
    <ol class="c3 lst-kix_szrzwqxtiqks-0 start" start="1">
        <li class="c10 li-bullet-2" id="h.r1uf4i2rpbkb"><span class="c23">Predict Accurate Stock Prices: Use machine
                learning to predict stock prices accurately for informed decisions.</span></li>
        <li class="c10 li-bullet-4" id="h.yvyioq6rrzxf"><span class="c23">Provide Real-Time Insights: Offer immediate
                predictions for quick responses to market changes.</span></li>
        <li class="c10 li-bullet-2" id="h.6rm2rrpde9r6"><span class="c23">Simplify Stock Analysis: Make understanding
                stock trends easier through visualizations and user-friendly design.</span></li>
        <li class="c10 li-bullet-4" id="h.pnxouxgfn2cl"><span class="c23">Personalize User Experience: Customize user
                profiles and preferences for tailored predictions.</span></li>
        <li class="c10 li-bullet-4" id="h.ygdhmm6bgkoo"><span class="c23">Ensure Reliable Data: Use trusted sources like
                Yahoo Finance for accurate historical stock data.</span></li>
        <li class="c15 c90 li-bullet-4" id="h.59tcg5jt942v"><span class="c23">Empower Decision-Making: Give users
                data-driven insights for confident investment choices.</span></li>
    </ol>
    <p class="c9 c41" id="h.gdbglf2hqbio"><span class="c54 c89">Goals:</span></p>
    <ol class="c3 lst-kix_tmkljemhfot5-0 start" start="1">
        <li class="c4 li-bullet-3" id="h.kod6mcj8o879"><span class="c23">Develop an accurate stock price prediction
                platform.</span></li>
        <li class="c4 li-bullet-4" id="h.obl5zfg5j5ok"><span class="c23">Utilize machine learning algorithms for precise
                predictions.</span></li>
        <li class="c4 li-bullet-2" id="h.u1n5uut38wag"><span class="c23">Provide real-time insights to respond swiftly
                to market changes.</span></li>
        <li class="c4 li-bullet-3" id="h.wkyg9kd0feeo"><span class="c23">Enhance user understanding of stock market
                trends.</span></li>
        <li class="c4 li-bullet-4" id="h.pkbuicde9qvn"><span class="c23">Offer personalized user experiences and
                predictions.</span></li>
        <li class="c4 li-bullet-4" id="h.2wr01j11e7qd"><span class="c23">Ensure reliable data from trusted
                sources.</span></li>
        <li class="c4 li-bullet-3" id="h.tcb94rkdo0i8"><span class="c23">Empower users with data-driven
                decision-making.</span></li>
    </ol>
    <p class="c9 c20 c41" id="h.qp9qcptyvfm7"><span class="c5"></span></p>
    <p class="c66" id="h.3rdcrjn"><span class="c31">1.5 </span><a id="id.17dp8vu"></a><span class="c5">Risk
            Definition</span></p>
    <ul class="c3 lst-kix_g8yzcwlyeth4-0 start">
        <li class="c4 li-bullet-3" id="h.ur9yik40n2op"><span class="c23">Incorrect or delayed data from external sources
                affecting prediction accuracy.</span></li>
        <li class="c4 li-bullet-2" id="h.gg8jv0bw3e1z"><span class="c23">Challenges arising from complex machine
                learning algorithms.</span></li>
        <li class="c4 li-bullet-4" id="h.339hcegq4naa"><span class="c23">Difficulty in user navigation due to
                unintuitive interface design.</span></li>
        <li class="c4 li-bullet-3" id="h.svgqkl5onxax"><span class="c23">Reliance on a single data source, risking
                disruption in predictions.</span></li>
        <li class="c4 li-bullet-4" id="h.e1pfaexxvk2r"><span class="c23">Models too tailored to historical data, leading
                to inaccurate future predictions.</span></li>
        <li class="c4 li-bullet-4" id="h.l9iyb775rgxw"><span class="c23">Users not trusting or understanding
                predictions, resulting in low engagement.</span></li>
        <li class="c4 li-bullet-2" id="h.lffujgfeddhm"><span class="c23">The platform might struggle to handle a sudden
                surge in user traffic.</span></li>
    </ul>
    <p class="c0"><span class="c7"></span></p>
    <p class="c0"><span class="c7"></span></p>
    <p class="c0"><span class="c7"></span></p>
    <p class="c40 c20"><span class="c7"></span></p><a id="id.26in1rg"></a>
<h2>Chapter 2</h2>
    <p class="c60 c20"><span class="c17"></span></p>
    <h1 class="c35 c47"><span class="c61 c54">Overall Description</span></h1>
    <p class="c0"><span class="c13"></span></p>
    <p class="c35"><span class="c48">Our project centers on developing a web-based application designed to predict stock
            prices, aiding investors in their decision-making processes. Our primary objective is to offer a
            user-friendly and secure platform where investors can explore companies, delve into their histories, manage
            their portfolios, and gain insights into potential future stock performances. We harness the power of
            machine learning to anticipate stock values and present our findings through a seamless integration of
            front-end and back-end technologies.</span></p>
    <p class="c20 c55"><span class="c25"></span></p><a id="id.35nkun2"></a>
    <ol class="c3 lst-kix_list_2-1 start" start="1">
        <li class="c35 c36 li-bullet-5" id="h.1ksv4uv"><span class="c5">User Classes and Characteristics</span></li>
    </ol>
    <p class="c0" id="h.47xnx7dvhvlt"><span class="c5"></span></p>
    <p class="c35" id="h.yexk14rzwezm"><span class="c21">This project effectively creates a website that predicts future
            stock values and provides an overview of all stocks that an investor would be interested in, while also
            providing a safe and user-friendly experience. It lays the groundwork for future enhancements, such as the
            addition of sophisticated features such as forecasts and AI financial learning tools to make the website
            even more user-friendly.</span></p>
    <p class="c0" id="h.y4xygzjoveg7"><span class="c21"></span></p>
    <ul class="c3 lst-kix_4wm3mblyjxxm-0 start">
        <li class="c35 c28 li-bullet-3" id="h.1jxkqytr35ug"><span class="c21">&nbsp;To give users with reliable and fast
                stock price predictions.</span></li>
        <li class="c28 c35 li-bullet-4" id="h.iy860fhcqa0b"><span class="c21">&nbsp;Helping users to make educated
                investment decisions.</span></li>
        <li class="c35 c28 li-bullet-4" id="h.kgm0kcdbjrev"><span class="c21">&nbsp;To provide users with information
                about probable future price fluctuations By using past stock data and machine learning
                techniques.</span></li>
    </ul>
    <p class="c0" id="h.mo3lgqyruhps"><span class="c5"></span></p>
    <p class="c0" id="h.j9p8fphec8ko"><span class="c5"></span></p><a id="id.44sinio"></a>
    <ol class="c3 lst-kix_list_2-1" start="2">
        <li class="c9 c36 li-bullet-5" id="h.2jxsxqh"><span class="c5">User Needs</span></li>
    </ol>
    <p class="c9" id="h.h9wddngwjrmm"><span class="c21">Every day, across the globe, money exchanges hands with the aim
            of generating returns, and one of the most prevalent methods to achieve this is by investing in stocks. The
            stock market serves as a conduit through which individuals&#39; savings and investments are effectively
            directed into promising investment opportunities, yielding potential profits via capital gains. However,
            this venture carries inherent risks; stock prices can decline, leading to potential losses for investors.
            Recognizing this challenge, we have designed our stock prediction website. Our project focuses on creating
            an intuitive, informative platform that leverages machine learning to predict stock prices
            accurately.</span></p>
    <p class="c9 c20" id="h.6qa374iqe2bj"><span class="c21"></span></p>
    <p class="c9 c20" id="h.vfe9nugwzq10"><span class="c21"></span></p><a id="id.z337ya"></a>
    <ol class="c3 lst-kix_list_2-1" start="3">
        <li class="c9 c36 li-bullet-6" id="h.3j2qqm3"><span class="c5">Operating Environment</span></li>
    </ol>
    <p class="c9" id="h.6j81p2x0sp9c"><span class="c21">Operating Environment for the Advanced Stock Decision-making
            tool is given below:</span></p>
    <p class="c9 c20" id="h.8yfc69a1hw2q"><span class="c21"></span></p>
    <ul class="c3 lst-kix_9gxkjrtr8mi0-0 start">
        <li class="c16 c50 c28 li-bullet-3"><span class="c6">Operating system: Any kind of OS which supports
                browsing.</span></li>
        <li class="c16 c50 c28 li-bullet-3"><span class="c6">Database: PostgreSQL</span></li>
        <li class="c16 c50 c28 li-bullet-4"><span class="c6">Platform: HTML, Django, CSS, JavaScript,
                Bootstrap,Python,Machine Learning, Yahoo finance API, Deep Learning Models.</span></li>
    </ul>
    <p class="c9 c20" id="h.5q6vy355wile"><span class="c5"></span></p><a id="id.1y810tw"></a>
    <ol class="c3 lst-kix_list_2-1" start="4">
        <li class="c11 li-bullet-5" id="h.4i7ojhp"><span class="c5">Constraints</span></li>
    </ol>
    <p class="c66 c20" id="h.1vs7m6qm2nm2"><span class="c5"></span></p>
    <ul class="c3 lst-kix_5sa1c7fxoaiy-0 start">
        <li class="c28 c33 li-bullet-4"><span class="c46">Our website should enable users to analyze stock prices
                providing a comprehensive view of price movements.</span></li>
        <li class="c50 c28 c57 li-bullet-3"><span class="c48 c70">The developed system must work on customers to better
                understand where to invest their money.</span></li>
        <li class="c56 c50 c28 li-bullet-3"><span class="c46">We have to finish the project step by step following all
                the requirements.</span></li>
    </ul>
    <p class="c50 c20 c56"><span class="c46"></span></p>
    <p class="c56 c50 c20"><span class="c46"></span></p><a id="id.2xcytpi"></a>
    <ol class="c3 lst-kix_list_2-1" start="5">
        <li class="c9 c36 li-bullet-7" id="h.1ci93xb"><span class="c5">Assumptions</span></li>
    </ol>
    <p class="c9 c20" id="h.we6c81e5khxr"><span class="c5"></span></p>
    <ul class="c3 lst-kix_wt1tem3uus9i-0 start">
        <li class="c16 c50 c28 li-bullet-3"><span class="c21">Users can read and write English.</span></li>
        <li class="c16 c50 c28 li-bullet-3"><span class="c21">Users have devices that support internet service.</span>
        </li>
        <li class="c16 c50 c28 li-bullet-3"><span class="c21">Users have an internet connection .</span></li>
        <li class="c16 c50 c28 li-bullet-2"><span class="c21">Users are familiar with web browsing and can interact with
                website</span></li>
        <li class="c16 c28 c50 li-bullet-3"><span class="c21">The stock market is active</span></li>
    </ul>
    <p class="c9 c20 c84" id="h.fx5xej769cwx"><span class="c5"></span></p>
    <p class="c0"><span class="c7"></span></p>
    <p class="c0"><span class="c7"></span></p>
    <p class="c0"><span class="c7"></span></p>
    <p class="c40 c20"><span class="c7"></span></p><a id="id.3whwml4"></a>
<h2>Chapter 3</h2>
    <p class="c60 c20"><span class="c17"></span></p>
    <h1 class="c35 c47"><span class="c61 c54">Requirements</span></h1>
    <p class="c55 c20"><span class="c25"></span></p><a id="id.qsh70q"></a>
 <h3> 3.1 Functional Requirements</h3>
    <p class="c0" id="h.w3n6zd60shd7"><span class="c5"></span></p>
    <ol class="c3 lst-kix_72yhkrt5rjis-0 start" start="1">
        <li class="c35 c28 li-bullet-4" id="h.xxlrfytg4wws"><span class="c5">User Management:</span></li>
    </ol>
    <p class="c35" id="h.dxpxq7n29rgl"><span class="c48">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span
            class="c48 c52">Users </span><span class="c48 c54 c52">&nbsp;should be provided with &nbsp;a dedicated and
            user-friendly interface that allows users to create a comprehensive personal profile, ensuring a
            personalized and efficient user experience.</span></p>
    <p class="c0" id="h.678o0uvb318h"><span class="c48 c54 c52"></span></p>
    <ul class="c3 lst-kix_ys8wgr9a4usa-0 start">
        <li class="c35 c28 li-bullet-2" id="h.77zcbqptlter"><span class="c52 c58 c79">Signup:</span></li>
    </ul>
    <ul class="c3 lst-kix_ys8wgr9a4usa-1 start">
        <li class="c1 li-bullet-4" id="h.yr2uwqpo4vo3"><span class="c6">The user shall be offered a registration
                form.</span></li>
        <li class="c1 li-bullet-2" id="h.ohu01wvujfey"><span class="c6">The user shall be prompted to provide a unique
                username.</span></li>
        <li class="c1 li-bullet-4" id="h.tr6q449ph369"><span class="c6">The user shall be required to input a valid
                email address.</span></li>
        <li class="c1 li-bullet-3" id="h.carz0c6br9qv"><span class="c6">The user shall be directed to set a secure
                password.</span></li>
        <li class="c1 li-bullet-3" id="h.kdazjpvplwo6"><span class="c6">The user shall be notified with password
                constraints to validate a unique password.</span></li>
        <li class="c1 li-bullet-3" id="h.n05nfz91b11v"><span class="c6">After the user submits, the system should
                validate the provided details and check for duplicate or invalid entries.</span></li>
    </ul>
    <p class="c16" id="h.s4m11cksos2t"><span class="c6">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span></p>
    <ul class="c3 lst-kix_4tmf9xz387il-0 start">
        <li class="c16 c28 li-bullet-3" id="h.ss7k3usqugbx"><span class="c26">Login Interface:</span></li>
    </ul>
    <ul class="c3 lst-kix_4tmf9xz387il-1 start">
        <li class="c1 li-bullet-4" id="h.ximjqwmlyzd5"><span class="c6">Users shall be presented with a clear login
                interface requiring username/email and password as inputs.</span></li>
        <li class="c1 li-bullet-4" id="h.sa502o8p7uz2"><span class="c6">The interface shall include features like a
                &quot;Forgot Password?&quot; link to aid users who can&#39;t remember their credentials.</span></li>
        <li class="c1 li-bullet-3" id="h.ay4usmrhid1r"><span class="c54 c22 c52">The system shall cross-verify the
                entered credentials with the stored user database.</span></li>
        <li class="c1 li-bullet-3" id="h.resfw39pbrei"><span class="c22 c52 c54">Upon successful login, the system shall
                create a secure session for the user.</span></li>
        <li class="c1 li-bullet-3" id="h.7wl5kw8kpjm8"><span class="c54 c22 c52">The user shall remain authenticated for
                the duration of this session or until they choose to log out.</span></li>
    </ul>
    <p class="c16 c20 c49" id="h.krdtly66pjz7"><span class="c6"></span></p>
    <ul class="c3 lst-kix_ieqm7bap1x29-0 start">
        <li class="c16 c28 li-bullet-3" id="h.p83h3v6n8nw1"><span class="c26">Profile Customization:</span></li>
    </ul>
    <ul class="c3 lst-kix_ieqm7bap1x29-1 start">
        <li class="c1 li-bullet-4" id="h.fi8gzqirquxs"><span class="c22">Users</span><span class="c6">, after
                registering, shall be directed to a profile customization page.</span></li>
        <li class="c1 li-bullet-3" id="h.dz7fnzp7cx1f"><span class="c6">The user shall be given fields to input their
                date of birth.</span></li>
        <li class="c1 li-bullet-4" id="h.uo7vp08mp7uj"><span class="c6">The user shall be able to specify their
                address.</span></li>
        <li class="c1 li-bullet-4" id="h.n5sj257tzlse"><span class="c6">The user shall have the provision to enter their
                phone number.</span></li>
        <li class="c1 li-bullet-4" id="h.93femx6g55g6"><span class="c6">The system shall provide users with the option
                to link their profile to various social media accounts.</span></li>
    </ul>
    <p class="c16 c20 c49" id="h.n73t1kclp6bb"><span class="c6"></span></p>
    <ul class="c3 lst-kix_ieqm7bap1x29-1">
        <li class="c1 li-bullet-3" id="h.g43k83xdecbz"><span class="c6">Linking to social media accounts shall be for
                the purpose of easier sharing and connectivity and shall be optional for the user.</span></li>
    </ul>
    <p class="c16 c20" id="h.ihzfden1203n"><span class="c59 c54 c58"></span></p>
    <p class="c16" id="h.o020li9vq8it"><span class="c5">2)Stock Portfolio:</span></p>
    <p class="c16 c20" id="h.b8kb74jipr0v"><span class="c5"></span></p>
    <p class="c16" id="h.hr43vy5cyyap"><span class="c32">Users should have access to an easy and engaging interface that
            allows them to successfully manage and track their investments. This dashboard should enable users to
            visualize their holdings, view profit and loss measures, and make educated decisions based on extensive data
            analytics, delivering a holistic and seamless investing journey.</span></p>
    <p class="c16" id="h.9y7m8dvf6dpe"><span class="c5">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span></p>
    <ul class="c3 lst-kix_fjn4whr0zdfx-0 start">
        <li class="c1 li-bullet-4" id="h.t0xxq7a2hx1x"><span class="c26">Add stocks:</span></li>
    </ul>
    <ul class="c3 lst-kix_fjn4whr0zdfx-1 start">
        <li class="c16 c27 li-bullet-2" id="h.xqonqbghstju"><span class="c6">Users should be able add specific stock to
                their portfolio.</span></li>
    </ul>
    <ul class="c3 lst-kix_fjn4whr0zdfx-0">
        <li class="c1 li-bullet-4" id="h.b7ngqghtib2d"><span class="c26">View Portfolio:</span></li>
    </ul>
    <ul class="c3 lst-kix_fjn4whr0zdfx-1 start">
        <li class="c16 c27 li-bullet-4" id="h.btjcahj645t6"><span class="c6">Users can view a list of their stocks,
                including the current price, change percentage, and total value.</span></li>
    </ul>
    <ul class="c3 lst-kix_fjn4whr0zdfx-0">
        <li class="c1 li-bullet-3" id="h.vh4xjhjhkeoc"><span class="c26">Update and Delete Portfolio:</span></li>
    </ul>
    <ul class="c3 lst-kix_fjn4whr0zdfx-1 start">
        <li class="c16 c27 li-bullet-4" id="h.33mif67gs30y"><span class="c6">Users can update the number of shares for
                each stock in their portfolio.</span></li>
        <li class="c16 c27 li-bullet-4" id="h.jxw42cqcno6u"><span class="c6">Users can remove stocks from their
                portfolio.</span></li>
    </ul>
    <p class="c16" id="h.56atqzl0kfpu"><span class="c6">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span></p>
    <p class="c16" id="h.8rzhdguuwp51"><span class="c2">3)Stock Market Information:</span></p>
    <p class="c16 c20" id="h.8882qx6aiqp2"><span class="c2"></span></p>
    <p class="c16" id="h.kq85pkao5wgm"><span class="c32">Users should have access to a comprehensive and real-time data
            platform that provides them with the most recent stock market trends, news, and analytics. This platform
            should make it easy to navigate between equities, commodities, and indices, as well as provide users with
            tools for in-depth research, ensuring they are well-informed and can effectively manage their
            investments.</span></p>
    <p class="c16 c20" id="h.csi3x57djlql"><span class="c2"></span></p>
    <ul class="c3 lst-kix_gxusvhq7v3ir-0 start">
        <li class="c1 li-bullet-2" id="h.y9kl0g60itx0"><span class="c26">Real time Stock Data:</span></li>
    </ul>
    <ul class="c3 lst-kix_gxusvhq7v3ir-1 start">
        <li class="c16 c27 li-bullet-4" id="h.kjllap7yjkf8"><span class="c6">Users will be presented with updated stock
                prices, percentage changes, and volume for that particular day.</span></li>
        <li class="c16 c27 li-bullet-3" id="h.xs6ofm3tr94c"><span class="c6">Users will be able to see trending and new
                stocks on a weekly basis.&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span></li>
    </ul>
    <ul class="c3 lst-kix_gxusvhq7v3ir-0">
        <li class="c1 li-bullet-2" id="h.50vfkm4bpgbk"><span class="c26">Market Indices:</span></li>
    </ul>
    <ul class="c3 lst-kix_gxusvhq7v3ir-1 start">
        <li class="c16 c27 li-bullet-3" id="h.4znamupepq85"><span class="c6">Users will be displayed prominent stock
                market indices like the S&amp;P 500,NASDAQ.</span></li>
    </ul>
    <ul class="c3 lst-kix_gxusvhq7v3ir-0">
        <li class="c1 li-bullet-3" id="h.2vr4pr6jklye"><span class="c26">Stock Search:</span></li>
    </ul>
    <ul class="c3 lst-kix_gxusvhq7v3ir-1 start">
        <li class="c16 c27 li-bullet-4" id="h.cl12d3o47n2c"><span class="c6">Users should be able to search for specific
                stocks using stock symbols or company names.</span></li>
    </ul>
    <p class="c16 c20" id="h.4ap2a6effxm3"><span class="c6"></span></p>
    <p class="c16 c20" id="h.wuah8ph06wuj"><span class="c6"></span></p>
    <p class="c16 c20 c43" id="h.pidj0wjx5tpf"><span class="c6"></span></p>
    <p class="c16 c20" id="h.hzpjb8tb252"><span class="c2"></span></p>
    <p class="c16 c20" id="h.mne18w7qiov2"><span class="c2"></span></p>
    <p class="c16 c20" id="h.7egvc2e9jlln"><span class="c2"></span></p>
    <p class="c16 c20" id="h.sb02se9hk3t7"><span class="c2"></span></p>
    <p class="c16" id="h.g248y5qzwjk5"><span class="c2">4)Trading:</span></p>
    <p class="c16 c20" id="h.wmosd11pesba"><span class="c2"></span></p>
    <p class="c16" id="h.y5bcq0cqnxab"><span class="c32">Users should have a straightforward interface to execute trades
            efficiently. The platform must offer real-time price tracking, simple buy/sell options, and clear
            transaction history, ensuring a seamless and informed trading experience.</span></p>
    <p class="c16 c20" id="h.nh153h51lf87"><span class="c32"></span></p>
    <ul class="c3 lst-kix_cr08ez411ld1-0 start">
        <li class="c1 li-bullet-4" id="h.covvi2gcpqff"><span class="c26">Buy and Sell Stocks:</span></li>
    </ul>
    <ul class="c3 lst-kix_cr08ez411ld1-1 start">
        <li class="c16 c27 li-bullet-4" id="h.nsctladpl0gn"><span class="c6">Users can purchase stocks, specifying the
                number of shares and order type (e.g., market order, limit order).</span></li>
        <li class="c16 c27 li-bullet-3" id="h.tkzw08btjkei"><span class="c6">Users can sell their stocks for successful
                trade.</span></li>
        <li class="c16 c27 li-bullet-4" id="h.67c9vl8n2c5w"><span class="c6">Price updates are given at an interval ,
                thus users are notified with real time price data.</span></li>
    </ul>
    <ul class="c3 lst-kix_cr08ez411ld1-0">
        <li class="c1 li-bullet-4" id="h.29ewgzf7eegp"><span class="c26">Order History:</span></li>
    </ul>
    <ul class="c3 lst-kix_cr08ez411ld1-1 start">
        <li class="c16 c27 li-bullet-4" id="h.ncjb1k9i7w0d"><span class="c6">Users shall be able to view a detailed log
                of all their past trades, including date, price, and quantity.</span></li>
        <li class="c16 c27 li-bullet-3" id="h.cunjx2kmzhbx"><span class="c6">Filtering options by date, instrument, or
                trade type shall be available.</span></li>
    </ul>
    <p class="c16 c20" id="h.bvhnc5szdujm"><span class="c6"></span></p>
    <p class="c16 c20" id="h.i6oet0d92opq"><span class="c6"></span></p>
    <p class="c16" id="h.apznq6qt0e2q"><span class="c2">5)Predictions:</span></p>
    <p class="c16" id="h.oz09n08unwv"><span class="c2">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span></p>
    <p class="c16" id="h.armlzyvynna6"><span class="c6">Users should be presented with an intuitive interface to gauge
            future stock prices effectively. The platform must display predictive graphs based on user-selected
            timeframes, offer real-time projected price movements, and provide clear indicators of prediction
            reliability, ensuring a comprehensive and informed forecasting experience.</span></p>
    <p class="c16 c20" id="h.fy39nj3br8iv"><span class="c6"></span></p>
    <p class="c16 c20" id="h.8aripp19xvq8"><span class="c6"></span></p>
    <ul class="c3 lst-kix_lfzrjh5nlvuf-0 start">
        <li class="c1 li-bullet-4" id="h.di8s9ac4b0u7"><span class="c26">TimeFrame Selection:</span></li>
    </ul>
    <ul class="c3 lst-kix_lfzrjh5nlvuf-1 start">
        <li class="c16 c27 li-bullet-4" id="h.99h85jj5hr6t"><span class="c6">Users should be able to specify a timeframe
                (e.g., one day, one week, or one month) for which they want forecasts.</span></li>
        <li class="c16 c27 li-bullet-3" id="h.f1pti5qt162g"><span class="c6">A date picker or slider can let you modify
                the timeframe.</span></li>
    </ul>
    <p class="c16 c20 c43" id="h.qdtagq237mma"><span class="c6"></span></p>
    <ul class="c3 lst-kix_lfzrjh5nlvuf-0">
        <li class="c1 li-bullet-2" id="h.54afg7e3fb2k"><span class="c26">Graphical Representation and Accuracy
                Indicator:</span></li>
    </ul>
    <ul class="c3 lst-kix_lfzrjh5nlvuf-1 start">
        <li class="c16 c27 li-bullet-4" id="h.9xj3zimnw29d"><span class="c6">Users are shown a prediction graph
                displaying probable price trajectories will be constructed based on the user-selected timeframe.</span>
        </li>
        <li class="c16 c27 li-bullet-3" id="h.qvxi2vv96sdu"><span class="c6">Past data, up to and including the present
                date, should be available for context.</span></li>
    </ul>
    <p class="c16 c20" id="h.o4nxpl2i10f0"><span class="c6"></span></p>
    <ul class="c3 lst-kix_lfzrjh5nlvuf-0">
        <li class="c1 li-bullet-3" id="h.mliabzvzof04"><span class="c26">Next Day Price Point:</span></li>
    </ul>
    <ul class="c3 lst-kix_lfzrjh5nlvuf-1 start">
        <li class="c16 c27 li-bullet-3" id="h.2k6m8n8ys08g"><span class="c6">The system shall clearly highlight and
                provide a numerical value for the predicted price of the next trading day.</span></li>
    </ul>
    <p class="c16 c20 c49" id="h.rvlm6intnvnf"><span class="c6"></span></p>
    <p class="c16" id="h.q9rss3pjm8wq"><span class="c6">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span></p>
    <p class="c16 c20" id="h.qzn6u62goomk"><span class="c2"></span></p>
    <p class="c16 c20" id="h.xb61dxq3scmh"><span class="c2"></span></p>
    <p class="c16 c20" id="h.7dvrhtmmndnq"><span class="c2"></span></p>
    <p class="c16" id="h.49iz2ta4y6dm"><span class="c2">6)News Alerts and AI Education:</span></p>
    <p class="c16 c20" id="h.rbhctqdxxcbr"><span class="c2"></span></p>
    <p class="c16 c20" id="h.2joxybtx1enk"><span class="c2"></span></p>
    <p class="c16" id="h.nrg1zby46teo"><span class="c32">Users should receive timely news notifications as well as
            AI-driven instructional content suited to their specific interests. The platform should prioritize real-time
            financial news updates, organize them for easier consumption, and provide AI-curated trading and investing
            strategy courses. This combination guarantees that consumers are always informed and always learning,
            enhancing their Stockify investment journey.</span></p>
    <p class="c16 c20" id="h.aoz1t2j0s9ct"><span class="c32"></span></p>
    <ul class="c3 lst-kix_wk9pyqoy8ucf-0 start">
        <li class="c1 li-bullet-4" id="h.6pht2cjlwsi0"><span class="c54 c58 c85">Real-time news Alert:</span></li>
    </ul>
    <ul class="c3 lst-kix_wk9pyqoy8ucf-1 start">
        <li class="c16 c27 li-bullet-4" id="h.nycw6ihxqbci"><span class="c32">Users will be notified in real time of key
                financial events, market moves, or stock-specific news affecting their portfolio.</span></li>
        <li class="c16 c27 li-bullet-4" id="h.xyt0wwem6je3"><span class="c32">The platform should allow users to
                customize alert settings (for example, frequency, specific stocks, and general market news).</span></li>
        <li class="c16 c27 li-bullet-4" id="h.o8n5zebup0yt"><span class="c32">Each alert should provide a brief summary
                as well as a link to the full news piece.</span></li>
    </ul>
    <p class="c16 c20" id="h.dk9baxpjne3j"><span class="c32"></span></p>
    <ul class="c3 lst-kix_wk9pyqoy8ucf-0">
        <li class="c1 li-bullet-4" id="h.k1pk12uhxyxy"><span class="c26">AI-based Finance Tools and Stock Trading
                Content:</span></li>
    </ul>
    <ul class="c3 lst-kix_wk9pyqoy8ucf-1 start">
        <li class="c16 c27 li-bullet-3" id="h.lv029zayxrj9"><span class="c6">The system will include AI-powered tools to
                help users manage their portfolios, identify risks, and plan their investment strategies.</span></li>
        <li class="c16 c27 li-bullet-4" id="h.m30wvokdwbtu"><span class="c6">Users may have access to AI-curated
                material, such as articles, videos, and lessons on stock trading strategies, market analysis, and
                investment concepts.</span></li>
        <li class="c16 c27 li-bullet-4" id="h.dpofo6zfutv2"><span class="c6">The AI should learn from user interactions
                in order to improve tool functionality and personalize content suggestions.</span></li>
    </ul>
    <p class="c16 c20" id="h.zfxgrwtip8y0"><span class="c26"></span></p>
    <p class="c0" id="h.bgkhuvcgs521"><span class="c26"></span></p>
    <p class="c0" id="h.3afey1vl52j7"><span class="c26"></span></p><a id="id.1pxezwc"></a>
<h3> 3.2 Non Functional Requirements<h3>
    <p class="c9 c20" id="h.qytq8offlspx"><span class="c5"></span></p>
    <ul class="c3 lst-kix_1nohaocm9kx1-0 start">
        <li class="c9 c28 li-bullet-3" id="h.dci1zqv8k0eo"><span class="c5">Performance Requirements:</span></li>
    </ul>
    <ul class="c3 lst-kix_1nohaocm9kx1-1 start">
        <li class="c9 c15 li-bullet-4" id="h.zb43cfpfamwe"><span class="c32">Stockify must respond to user requests
                within two seconds under normal load conditions.</span></li>
        <li class="c9 c15 li-bullet-4" id="h.ab8xjxhsuro"><span class="c32">The system must handle multiple concurrent
                users without delay.</span></li>
    </ul>
    <p class="c9 c20" id="h.vv4xassuuql"><span class="c6"></span></p>
    <ul class="c3 lst-kix_1nohaocm9kx1-0">
        <li class="c9 c28 li-bullet-2" id="h.z4kbxw20b272"><span class="c5">Security Requirements:</span></li>
    </ul>
    <ul class="c3 lst-kix_1nohaocm9kx1-1 start">
        <li class="c9 c15 li-bullet-4" id="h.sh3ws6whljz2"><span class="c6">User data, especially sensitive financial
                details, should be encrypted both in transit and at rest.</span></li>
        <li class="c9 c15 li-bullet-4" id="h.ltsf7074c9ab"><span class="c6">Perform security audits quarterly to
                identify potential vulnerabilities.</span></li>
    </ul>
    <p class="c9 c20" id="h.4qumuxic3zwc"><span class="c6"></span></p>
    <ul class="c3 lst-kix_ao424gq5avy0-0 start">
        <li class="c9 c28 li-bullet-4" id="h.sgrfmqjagpxc"><span class="c5">Safety Requirements:</span></li>
    </ul>
    <ul class="c3 lst-kix_ao424gq5avy0-1 start">
        <li class="c9 c15 li-bullet-3" id="h.lvhuz8ke1ehh"><span class="c6">System must be fully secured for not to
                cause any sort of harm to the users.</span></li>
    </ul>
    <p class="c9 c20 c49" id="h.j3vbef5rj86v"><span class="c54 c22 c52"></span></p>
    <ul class="c3 lst-kix_4eldgzal9d8o-0 start">
        <li class="c9 c28 li-bullet-4" id="h.vd4m25y8wxdc"><span class="c5">Integration:
                &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span></li>
    </ul>
    <ul class="c3 lst-kix_4eldgzal9d8o-1 start">
        <li class="c9 c15 li-bullet-4" id="h.o4x78wbmjqz7"><span class="c22">Stockify must integrate seamlessly with
                various external news sources, stock exchanges, and other finance-related APIs.</span></li>
    </ul>
    <p class="c0"><span class="c7"></span></p>
    <p class="c0"><span class="c7"></span></p>
    <p class="c0"><span class="c7"></span></p>
    <p class="c0"><span class="c7"></span></p>
    <p class="c0"><span class="c7"></span></p>
    <p class="c0"><span class="c7"></span></p>
    <p class="c0"><span class="c7"></span></p>
    <p class="c0"><span class="c7"></span></p>
    <p class="c0"><span class="c7"></span></p>
    <p class="c0"><span class="c7"></span></p>
    <p class="c0"><span class="c7"></span></p>
    <p class="c0"><span class="c7"></span></p>
    <p class="c0"><span class="c7"></span></p>
    <p class="c0"><span class="c7"></span></p>
    <p class="c0"><span class="c7"></span></p>
    <p class="c55 c20"><span class="c54 c71"></span></p><a id="id.2p2csry"></a>
    <h1 class="c67" id="h.147n2zr"><span class="c54 c61">Appendices</span></h1>
    <p class="c0"><span class="c29"></span></p>
    <p class="c0"><span class="c29"></span></p>
    <p class="c0"><span class="c29"></span></p>
    <p class="c0"><span class="c29"></span></p>
    <p class="c0"><span class="c29"></span></p>
    <p class="c0"><span class="c29"></span></p>
    <p class="c0"><span class="c29"></span></p>
    <p class="c0"><span class="c29"></span></p>
    <p class="c0"><span class="c29"></span></p>
    <p class="c0"><span class="c29"></span></p>
    <p class="c37 c20"><span class="c91 c54 c94"></span></p>
    <p class="c83"><span class="c18">5</span></p>
    <p class="c0"><span class="c18"></span></p>
    <p class="c0"><span class="c18"></span></p>
    <p class="c0"><span class="c18"></span></p>
    <p class="c0"><span class="c18"></span></p><a id="id.3o7alnk"></a>
    <p class="c38" id="h.23ckvvd"><span class="c19">Appendix A</span></p>
    <p class="c20 c60"><span class="c17"></span></p>
    <h1 class="c35 c47"><span class="c61 c54">Glossary</span></h1>
    <p class="c0"><span class="c13"></span></p>
    <ul class="c3 lst-kix_2f7yqebw5iu0-0 start">
        <li class="c35 c28 li-bullet-2"><span class="c31 c58">UI</span><span class="c51">: UI stands for &quot;User
                Interface.&quot; It refers to the graphical or visual elements and controls that enable users to
                interact with a computer program, software application, website, or electronic device. The primary
                purpose of a user interface is to facilitate effective communication between the user and the system,
                making it easier for users to input commands and receive feedback or information.</span></li>
        <li class="c35 c28 li-bullet-4"><span class="c31 c58">AI:</span><span class="c51">&nbsp;AI, or &quot;Artificial
                Intelligence,&quot; refers to the simulation of human intelligence processes by machines, especially
                computer systems. These processes include learning (the acquisition of information and rules for using
                that information), reasoning (using rules to reach approximate or definite conclusions), and
                self-correction.</span></li>
    </ul>
    <p class="c0 c84"><span class="c51"></span></p>
    <p class="c0"><span class="c51"></span></p>
</body>

</html>
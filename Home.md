Welcome to the docs wiki!
# 2025-03-09T02:32:27.0460531Z ##[debug]Evaluating condition for step: 'Use Node.js 18.x'
2025-03-09T02:32:27.0463482Z ##[debug]Evaluating: success()
2025-03-09T02:32:27.0464666Z ##[debug]Evaluating success:
2025-03-09T02:32:27.0465858Z ##[debug]=> true
2025-03-09T02:32:27.0467320Z ##[debug]Result: true
2025-03-09T02:32:27.0468879Z ##[debug]Starting: Use Node.js 18.x
2025-03-09T02:32:27.0503821Z ##[debug]Register post job cleanup for action: actions/setup-node@v4
2025-03-09T02:32:27.0524440Z ##[debug]Loading inputs
2025-03-09T02:32:27.0536590Z ##[debug]Evaluating: matrix.node-version
2025-03-09T02:32:27.0537497Z ##[debug]Evaluating Index:
2025-03-09T02:32:27.0538283Z ##[debug]..Evaluating matrix:
2025-03-09T02:32:27.0539093Z ##[debug]..=> Object
2025-03-09T02:32:27.0539813Z ##[debug]..Evaluating String:
2025-03-09T02:32:27.0540558Z ##[debug]..=> 'node-version'
2025-03-09T02:32:27.0541394Z ##[debug]=> '18.x'
2025-03-09T02:32:27.0542089Z ##[debug]Result: '18.x'
2025-03-09T02:32:27.0557442Z ##[debug]Evaluating: (((github.server_url == 'https://github.com') && github.token) || '')
2025-03-09T02:32:27.0558633Z ##[debug]Evaluating Or:
2025-03-09T02:32:27.0561316Z ##[debug]..Evaluating And:
2025-03-09T02:32:27.0563659Z ##[debug]....Evaluating Equal:
2025-03-09T02:32:27.0565244Z ##[debug]......Evaluating Index:
2025-03-09T02:32:27.0566048Z ##[debug]........Evaluating github:
2025-03-09T02:32:27.0567024Z ##[debug]........=> Object
2025-03-09T02:32:27.0567784Z ##[debug]........Evaluating String:
2025-03-09T02:32:27.0568558Z ##[debug]........=> 'server_url'
2025-03-09T02:32:27.0569386Z ##[debug]......=> 'https://github.com'
2025-03-09T02:32:27.0570196Z ##[debug]......Evaluating String:
2025-03-09T02:32:27.0570973Z ##[debug]......=> 'https://github.com'
2025-03-09T02:32:27.0574634Z ##[debug]....=> true
2025-03-09T02:32:27.0575582Z ##[debug]....Evaluating Index:
2025-03-09T02:32:27.0576492Z ##[debug]......Evaluating github:
2025-03-09T02:32:27.0577281Z ##[debug]......=> Object
2025-03-09T02:32:27.0578013Z ##[debug]......Evaluating String:
2025-03-09T02:32:27.0578780Z ##[debug]......=> 'token'
2025-03-09T02:32:27.0579823Z ##[debug]....=> '***'
2025-03-09T02:32:27.0580687Z ##[debug]..=> '***'
2025-03-09T02:32:27.0581934Z ##[debug]=> '***'
2025-03-09T02:32:27.0587058Z ##[debug]Expanded: ((('https://github.com' == 'https://github.com') && '***') || '')
2025-03-09T02:32:27.0588183Z ##[debug]Result: '***'
2025-03-09T02:32:27.0590992Z ##[debug]Loading env
2025-03-09T02:32:27.0601419Z ##[group]Run actions/setup-node@v4
2025-03-09T02:32:27.0602165Z with:
2025-03-09T02:32:27.0602781Z   node-version: 18.x
2025-03-09T02:32:27.0603429Z   cache: npm
2025-03-09T02:32:27.0604072Z   always-auth: false
2025-03-09T02:32:27.0604728Z   check-latest: false
2025-03-09T02:32:27.0605549Z   token: ***
2025-03-09T02:32:27.0606185Z ##[endgroup]
2025-03-09T02:32:27.2300755Z ##[debug]isExplicit: 
2025-03-09T02:32:27.2302766Z ##[debug]explicit? false
2025-03-09T02:32:27.2307477Z ##[debug]isExplicit: 18.20.7
2025-03-09T02:32:27.2309684Z ##[debug]explicit? true
2025-03-09T02:32:27.2311444Z ##[debug]isExplicit: 20.18.3
2025-03-09T02:32:27.2312921Z ##[debug]explicit? true
2025-03-09T02:32:27.2314588Z ##[debug]isExplicit: 22.14.0
2025-03-09T02:32:27.2315956Z ##[debug]explicit? true
2025-03-09T02:32:27.2317588Z ##[debug]evaluating 3 versions
2025-03-09T02:32:27.2334206Z ##[debug]matched: 18.20.7
2025-03-09T02:32:27.2336149Z ##[debug]checking cache: /opt/hostedtoolcache/node/18.20.7/x64
2025-03-09T02:32:27.2337658Z ##[debug]Found tool in cache node 18.20.7 x64
2025-03-09T02:32:27.2338575Z Found in cache @ /opt/hostedtoolcache/node/18.20.7/x64
2025-03-09T02:32:27.2409543Z ::group::Environment details
2025-03-09T02:32:27.2410489Z ##[group]Environment details
2025-03-09T02:32:27.5653958Z node: v18.20.7
2025-03-09T02:32:27.5655086Z npm: 10.8.2
2025-03-09T02:32:27.5655492Z yarn: 1.22.22
2025-03-09T02:32:27.5656694Z ::endgroup::
2025-03-09T02:32:27.5657114Z ##[endgroup]
2025-03-09T02:32:27.5677221Z [command]/opt/hostedtoolcache/node/18.20.7/x64/bin/npm config get cache
2025-03-09T02:32:27.6891890Z /home/runner/.npm
2025-03-09T02:32:27.6957336Z ##[debug]npm's cache folder "/home/runner/.npm" configured for the root directory
2025-03-09T02:32:27.6963121Z ##[debug]followSymbolicLinks 'true'
2025-03-09T02:32:27.6989653Z ##[debug]followSymbolicLinks 'true'
2025-03-09T02:32:27.6990611Z ##[debug]implicitDescendants 'true'
2025-03-09T02:32:27.6991528Z ##[debug]matchDirectories 'true'
2025-03-09T02:32:27.6992425Z ##[debug]omitBrokenSymbolicLinks 'true'
2025-03-09T02:32:27.6994121Z ##[debug]Search path '/home/runner/work/docs/docs/yarn.lock'
2025-03-09T02:32:27.7002187Z ##[debug]/home/runner/work/docs/docs/yarn.lock
2025-03-09T02:32:27.7059328Z ##[debug]Found 1 files to hash.
2025-03-09T02:32:27.7060739Z ##[debug]primary key is node-cache-Linux-x64-npm-357e61dfc995f3bd506a5d1c0a9f8aa0fe1c6d8c858a9239c2e42888794e2d5b
2025-03-09T02:32:27.7062928Z ##[debug]Cache service version: v2
2025-03-09T02:32:27.7065937Z ##[debug]Resolved Keys:
2025-03-09T02:32:27.7067401Z ##[debug]["node-cache-Linux-x64-npm-357e61dfc995f3bd506a5d1c0a9f8aa0fe1c6d8c858a9239c2e42888794e2d5b"]
2025-03-09T02:32:27.7071467Z ##[debug]Checking zstd --quiet --version
2025-03-09T02:32:27.7124038Z ##[debug]1.5.7
2025-03-09T02:32:27.7126720Z ##[debug]zstd version: 1.5.7
2025-03-09T02:32:27.7134914Z ##[debug][Request] GetCacheEntryDownloadURL https://results-receiver.actions.githubusercontent.com/twirp/github.actions.results.api.v1.CacheService/GetCacheEntryDownloadURL
2025-03-09T02:32:27.9982434Z ##[debug][Response] - 200
2025-03-09T02:32:27.9985308Z ##[debug]Headers: {
2025-03-09T02:32:27.9985649Z ##[debug]  "content-length": "54",
2025-03-09T02:32:27.9985926Z ##[debug]  "content-type": "application/json",
2025-03-09T02:32:27.9986212Z ##[debug]  "date": "Sun, 09 Mar 2025 02:32:27 GMT",
2025-03-09T02:32:27.9986783Z ##[debug]  "x-github-backend": "Kubernetes",
2025-03-09T02:32:27.9987148Z ##[debug]  "x-github-request-id": "E882:27778:21BF3:3718E:67CCFDBB"
2025-03-09T02:32:27.9987452Z ##[debug]}
2025-03-09T02:32:27.9987844Z ##[debug]Body: {
2025-03-09T02:32:27.9988052Z ##[debug]  "ok": false,
2025-03-09T02:32:27.9988259Z ##[debug]  "signed_download_url": "",
2025-03-09T02:32:27.9988498Z ##[debug]  "matched_key": ""
2025-03-09T02:32:27.9988692Z ##[debug]}
2025-03-09T02:32:28.0011539Z ##[warning]Cache not found for keys: node-cache-Linux-x64-npm-357e61dfc995f3bd506a5d1c0a9f8aa0fe1c6d8c858a9239c2e42888794e2d5b
2025-03-09T02:32:28.0021046Z npm cache is not found
2025-03-09T02:32:28.0027062Z ##[add-matcher]/home/runner/work/_actions/actions/setup-node/v4/.github/tsc.json
2025-03-09T02:32:28.0046278Z ##[debug]Added matchers: 'tsc'. Problem matchers scan action output for known warning or error strings and report these inline.
2025-03-09T02:32:28.0047332Z ##[add-matcher]/home/runner/work/_actions/actions/setup-node/v4/.github/eslint-stylish.json
2025-03-09T02:32:28.0053803Z ##[debug]Added matchers: 'eslint-stylish'. Problem matchers scan action output for known warning or error strings and report these inline.
2025-03-09T02:32:28.0054718Z ##[add-matcher]/home/runner/work/_actions/actions/setup-node/v4/.github/eslint-compact.json
2025-03-09T02:32:28.0057367Z ##[debug]Added matchers: 'eslint-compact'. Problem matchers scan action output for known warning or error strings and report these inline.
2025-03-09T02:32:28.0099353Z ##[debug]Node Action run completed with exit code 0
2025-03-09T02:32:28.0102427Z ##[debug]Save intra-action state SETUP_NODE_CACHE_PACKAGE_MANAGER = npm
2025-03-09T02:32:28.0102868Z ##[debug]Save intra-action state CACHE_PATHS = ["/home/runner/.npm"]
2025-03-09T02:32:28.0103542Z ##[debug]Save intra-action state CACHE_KEY = node-cache-Linux-x64-npm-357e61dfc995f3bd506a5d1c0a9f8aa0fe1c6d8c858a9239c2e42888794e2d5b
2025-03-09T02:32:28.0104371Z ##[debug]Set output node-version = v18.20.7
2025-03-09T02:32:28.0104663Z ##[debug]Set output cache-hit = false
2025-03-09T02:32:28.0105274Z ##[debug]Finishing: Use Node.js 18.x
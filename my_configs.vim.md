
set colorcolumn=80
"let g:ycm_global_ycm_extra_conf = '~/.vim/.ycm_extra_conf.py'
"colorscheme molokai
"let g:rehash256 = 1

"colorscheme gruvbox
"colorscheme desert 
colorscheme delek 

set number


map <A-]> :vsp <CR>:exec("tag ".expand("<cword>"))<CR>
set tags=./tags;/

set shiftwidth=2
set tabstop=2

set background=dark

""""""""""""""""""""""""""""""""""""
let g:syntastic_cpp_include_dirs=[
  \'/usr/local/include/',
  \'/home/yuguess/hydra/CedarHelper/include',
  \'/home/yuguess/hydra/ProtoBufMsg/',
  \'/home/yuguess/hydra/Indicator/include',
  \'/home/yuguess/hydra/CedarJsonConfig/include',
  \'/home/yuguess/hydra/ProtoBufMsgHub/include',
  \'/home/yuguess/hydra/CedarHelper/include',
  \'/home/yuguess/hydra/StratBase/include',
  \'/home/yuguess/hydra/SmartOrderService/include',
  \'/home/yuguess/hydra/CTPTrade/include',
  \'/home/yuguess/hydra/CTPMarketData/include',
  \'/home/yuguess/hydra/QTSMarketData/include',
  \'/home/yuguess/hydra/ManualOrder/include',
  \'/home/yuguess/hydra/Backtester/include']
let g:syntastic_cpp_compiler_options = '-std=c++0x -Wno-write-strings'

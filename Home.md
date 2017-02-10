Welcome to the seven wiki!
## 本demo是介绍花生重构 使用的基本框架
 ### 1.MVP
 ### 2.retorfit2.0 + rxjava2.0
 ### 3.花生故事-关注页 使用MVP + retorfit2.0 + RxJava2.0的实现

### 1.MVP
    基类：
    BaseActivity  
       --ApiStores:apiStores -持有的一个retorfit网络框架的对象
       --CompositeDisposable：mCompositeDisposable -RxJava2.0中对View中持有的网络请求的应用持有，便于View被销毁之后 取消网络请求的绑定
       --暴露网络访问方法
    BaseFragment
       --CompositeDisposable：mCompositeDisposable -RxJava2.0中对View中持有的网络请求的应用持有，便于View被销毁之后 取消网络请求的绑定
    BasePresenter<V> 
       --ApiStores:apiStores -持有的一个retorfit网络框架的对象
       --CompositeDisposable：mCompositeDisposable -RxJava2.0中对View中持有的网络请求的应用持有，便于View被销毁之后 取消网络请求的绑定
    MvpActivity<P extends BasePresenter>
        --P mvpPresenter
    MvpFragment<P extends BasePresenter>
        --P mvpPresenter
    BindingActivity<B extends ViewDataBinding,P extneds BasePresenter>
        --B ViewDataBinding
        --P BasePresenter 
    BindingFragment<B extends ViewDataBinding,P extends BasePresenter>
        --B ViewDataBinding
        --P BasePresenter 
  
   ### 2.网络框架
     AppClient
        -- retorfit():retorfit; 静态的retorfit对象
     ApiStores
        -- 所有的网络请求的接口
     ApiCallback
        --对RxJava2.0返回数据的封装接口
     
  ###   3.花生故事 关注页
      FavoriteRecFragment:
        -- ViewWrapper的创建
        -- Presenter 获取数据
      FavoriteRecPresenter:
         --start() 初始化获取数据
         --load(page) 获取数据的网络请求封装
      FavoriteRecViewWrapper：
         --initView() 对ViewDataBinding的初始化

     推荐关注页的数据流向：
       FavoriteRecommendFragment.OnCreate();
        -- new FavoriteRecommendViewWrapper(binding)  
           mvpPresenter.start();
               -- load(page)
                   -- addSubscription(Flowable，ApiCallBack<FavoriteList>);
                       --onSuccess()
                           mvpView.setData(List<Object>);
                       --OnFailure()
                           mvpView.Error(errorCode);
     
    

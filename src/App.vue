<template>
  <t-config-provider :global-config="globalConfig">
    <section v-if="!authed" class="login-shell">
      <div class="login-panel">
        <div>
          <p class="eyebrow">PC Admin</p>
          <h1>记一笔日历管理后台</h1>
          <p class="login-subtitle">管理用户邀请、广告收益、Banner、跑马灯、数据源监听与 Mine 页配置。</p>
        </div>
        <t-form :data="loginForm" layout="vertical" @submit="login">
          <t-form-item label="用户名" name="username">
            <t-input v-model="loginForm.username" clearable />
          </t-form-item>
          <t-form-item label="密码" name="password">
            <t-input v-model="loginForm.password" type="password" clearable />
          </t-form-item>
          <t-button theme="primary" type="submit" block>登录后台</t-button>
        </t-form>
      </div>
    </section>

    <t-layout v-else class="admin-layout">
      <t-aside width="232px" class="side">
        <div class="brand">
          <div class="brand-mark">记</div>
          <div>
            <strong>记一笔日历</strong>
            <span>管理后台</span>
          </div>
        </div>
        <t-menu v-model="activeMenu" theme="light" class="nav-menu">
          <t-menu-item value="dashboard"><template #icon><dashboard-icon /></template>数据看板</t-menu-item>
          <t-menu-item value="users"><template #icon><usergroup-icon /></template>用户管理</t-menu-item>
          <t-menu-item value="ads"><template #icon><chart-bar-icon /></template>广告配置</t-menu-item>
          <t-menu-item value="marquee"><template #icon><notification-icon /></template>跑马灯配置</t-menu-item>
          <t-menu-item value="banners"><template #icon><image-icon /></template>Banner 管理</t-menu-item>
          <t-menu-item value="feedback"><template #icon><notification-icon /></template>用户反馈</t-menu-item>
          <t-menu-item value="system"><template #icon><setting-icon /></template>系统配置</t-menu-item>
          <t-menu-item value="sources"><template #icon><link-icon /></template>脚本与监听</t-menu-item>
          <t-menu-item value="mine"><template #icon><app-icon /></template>Mine 配置</t-menu-item>
        </t-menu>
      </t-aside>

      <t-layout>
        <t-header class="topbar">
          <div>
            <h2>{{ currentTitle }}</h2>
            <p>{{ currentDesc }}</p>
          </div>
          <div class="top-actions">
            <t-input v-model="apiBase" label="API" class="api-input" @blur="saveApiBase" />
            <t-button variant="outline" @click="reloadActive"><template #icon><refresh-icon /></template>刷新</t-button>
            <t-button theme="danger" variant="text" @click="logout">退出</t-button>
          </div>
        </t-header>

        <t-content class="content">
          <section v-show="activeMenu === 'dashboard'" class="page-stack">
            <div class="metric-grid">
              <article v-for="card in metricCards" :key="card.label" class="metric-card">
                <span>{{ card.label }}</span>
                <strong>{{ card.value }}</strong>
                <small>{{ card.hint }}</small>
              </article>
            </div>
            <div class="panel chart-panel">
              <div class="panel-head">
                <div>
                  <h3>用户增长趋势</h3>
                  <p>支持 7 / 30 / 365 天切换</p>
                </div>
                <t-radio-group v-model="trendDays" variant="default-filled" @change="loadDashboard">
                  <t-radio-button :value="7">7 天</t-radio-button>
                  <t-radio-button :value="30">30 天</t-radio-button>
                  <t-radio-button :value="365">365 天</t-radio-button>
                </t-radio-group>
              </div>
              <div ref="trendChartRef" class="chart"></div>
            </div>
          </section>

          <section v-show="activeMenu === 'users'" class="page-stack">
            <div class="panel">
              <div class="panel-head">
                <div>
                  <h3>用户列表</h3>
                  <p>可修改邀请人数，也可手动释放功能解锁登记。</p>
                </div>
                <div class="inline-tools">
                  <t-input v-model="userQuery.keyword" placeholder="用户ID / 昵称" clearable @enter="loadUsers" />
                  <t-select v-model="userQuery.status" clearable placeholder="活跃状态" class="short-select" @change="loadUsers">
                    <t-option value="active" label="活跃" />
                    <t-option value="inactive" label="不活跃" />
                    <t-option value="churned" label="流失" />
                  </t-select>
                  <t-button theme="primary" @click="loadUsers">搜索</t-button>
                </div>
              </div>
              <t-table row-key="user_id" :data="users" :columns="userColumns" :loading="loading.users" hover @sort-change="handleUserSort">
                <template #avatar="{ row }">
                  <t-avatar :image="looksLikeUrl(row.avatar) ? row.avatar : undefined">{{ looksLikeUrl(row.avatar) ? '' : row.avatar || '用' }}</t-avatar>
                </template>
                <template #features="{ row }">
                  <t-tag v-for="item in row.unlocked_features || []" :key="item" size="small" theme="primary" variant="light">{{ item }}</t-tag>
                </template>
                <template #status="{ row }">
                  <t-tag :theme="statusTheme(row.status)" variant="light">{{ statusLabel(row.status) }}</t-tag>
                </template>
                <template #invite_count_sort="{ row }">
                  {{ row.invite_count ?? 0 }}
                </template>
                <template #actions="{ row }">
                  <t-space>
                    <t-button size="small" variant="outline" @click="openInviteDialog(row)">改邀请</t-button>
                    <t-button size="small" variant="text" @click="openReleaseDialog(row)">释放登记</t-button>
                  </t-space>
                </template>
              </t-table>
              <t-pagination v-model="userQuery.page" v-model:page-size="userQuery.page_size" :total="usersTotal" @change="loadUsers" />
            </div>
          </section>

          <section v-show="activeMenu === 'ads'" class="page-stack">
            <div class="ad-grid">
              <article v-for="meta in adMetas" :key="meta.key" class="panel">
                <div class="panel-head compact">
                  <div>
                    <h3>{{ meta.title }}</h3>
                    <p>{{ adConfig[meta.key]?.description || meta.desc }}</p>
                  </div>
                  <t-switch v-model="adConfig[meta.key].enabled" />
                </div>
                <t-form :data="adConfig[meta.key]" layout="vertical">
                  <t-form-item label="正式广告位 ID">
                    <t-input v-model="adConfig[meta.key].unit_id" placeholder="adunit-xxx" />
                  </t-form-item>
                  <t-form-item label="A/B 测试广告位 ID">
                    <t-input v-model="adConfig[meta.key].test_unit_id" placeholder="adunit-test-xxx" />
                  </t-form-item>
                  <t-form-item v-if="meta.key === 'custom_ad'" label="卡片广告插入间隔">
                    <t-input-number v-model="customInsertInterval" :min="1" :max="20" theme="column" />
                  </t-form-item>
                  <t-form-item v-if="meta.key === 'banner'" label="展示位置">
                    <t-select v-model="adConfig.banner.position">
                      <t-option value="bottom" label="底部固定" />
                      <t-option value="home" label="首页 Banner" />
                    </t-select>
                  </t-form-item>
                </t-form>
              </article>
              <article class="panel">
                <div class="panel-head compact">
                  <div>
                    <h3>A/B 测试</h3>
                    <p>按比例切换正式广告位与测试广告位收益。</p>
                  </div>
                  <t-switch v-model="adConfig.ab_test.enabled" />
                </div>
                <t-form layout="vertical">
                  <t-form-item label="测试流量比例">
                    <t-slider v-model="abRatioPercent" :min="0" :max="100" :step="5" />
                    <span class="ratio">{{ abRatioPercent }}%</span>
                  </t-form-item>
                  <t-button theme="primary" block @click="saveAds">保存广告配置</t-button>
                </t-form>
              </article>
            </div>

            <div class="panel">
              <div class="panel-head">
                <div>
                  <h3>广告统计与用户贡献收益</h3>
                  <p>三种广告曝光、点击、预估收益和每个用户贡献收益。</p>
                </div>
                <div class="inline-tools">
                  <t-date-range-picker v-model="adStatsRange" allow-input clearable />
                  <t-button @click="loadAdStats">查询</t-button>
                </div>
              </div>
              <div class="metric-grid small">
                <article v-for="stat in adStatCards" :key="stat.label" class="metric-card">
                  <span>{{ stat.label }}</span>
                  <strong>{{ stat.value }}</strong>
                  <small>{{ stat.hint }}</small>
                </article>
              </div>
              <t-table row-key="user_id" :data="userContribution" :columns="contributionColumns" :loading="loading.adStats" hover>
                <template #estimated_revenue="{ row }">
                  {{ money(row.estimated_revenue) }}
                </template>
              </t-table>
            </div>
          </section>

          <section v-show="activeMenu === 'marquee'" class="page-stack">
            <div class="panel form-panel">
              <div class="panel-head">
                <div>
                  <h3>跑马灯配置</h3>
                  <p>动态控制是否展示、邀请目标、文案模板和轮播间隔。</p>
                </div>
              </div>
              <t-form :data="marquee" layout="vertical">
                <t-form-item label="启用">
                  <t-switch v-model="marquee.enabled" />
                </t-form-item>
                <t-form-item label="目标邀请人数">
                  <t-input-number v-model="marquee.target" :min="0" theme="column" />
                </t-form-item>
                <t-form-item label="文案模板">
                  <t-textarea v-model="marquee.text_template" :autosize="{ minRows: 3, maxRows: 5 }" />
                </t-form-item>
                <t-form-item label="轮播间隔 ms">
                  <t-input-number v-model="marquee.interval" :min="1000" :step="500" theme="column" />
                </t-form-item>
                <t-button theme="primary" @click="saveMarquee">保存跑马灯</t-button>
              </t-form>
            </div>
          </section>

          <section v-show="activeMenu === 'banners'" class="page-stack">
            <crud-panel title="Banner 管理" desc="首页 Banner 的增删改查和上线/下线。" button="新增 Banner" @add="openBannerDialog()">
              <t-table row-key="id" :data="banners" :columns="bannerColumns" :loading="loading.banners" hover>
                <template #image_url="{ row }">
                  <img v-if="row.image_url" :src="row.image_url" class="thumb" alt="" />
                </template>
                <template #status="{ row }">
                  <t-switch :value="row.status === 'active'" @change="(value: unknown) => toggleBanner(row, Boolean(value))" />
                </template>
                <template #actions="{ row }">
                  <t-space>
                    <t-button size="small" variant="outline" @click="openBannerDialog(row)">编辑</t-button>
                    <t-popconfirm content="确认删除这个 Banner？" @confirm="deleteBanner(row.id)">
                      <t-button size="small" theme="danger" variant="text">删除</t-button>
                    </t-popconfirm>
                  </t-space>
                </template>
              </t-table>
            </crud-panel>
          </section>


          <section v-show="activeMenu === 'feedback'" class="feedback-workspace">
            <aside class="feedback-list-panel">
              <div class="panel-head">
                <div>
                  <h3>用户反馈</h3>
                  <p>像聊天一样处理用户问题。</p>
                </div>
              </div>
              <div class="feedback-filters">
                <t-input v-model="feedbackQuery.keyword" placeholder="搜索内容 / 用户ID / 联系方式" clearable @enter="loadFeedback" />
                <t-select v-model="feedbackQuery.status" clearable placeholder="状态" @change="loadFeedback">
                  <t-option value="pending" label="待处理" />
                  <t-option value="processing" label="处理中" />
                  <t-option value="resolved" label="已解决" />
                  <t-option value="ignored" label="已忽略" />
                </t-select>
              </div>
              <div class="feedback-thread-list" :class="{ loading: loading.feedback }">
                <button
                  v-for="item in feedbackList"
                  :key="item.id"
                  class="feedback-thread"
                  :class="{ active: selectedFeedback?.id === item.id }"
                  type="button"
                  @click="selectFeedback(item)"
                >
                  <span class="thread-avatar">用</span>
                  <span class="thread-main">
                    <span class="thread-title">
                      <strong>{{ item.contact || '小程序用户' }}</strong>
                      <small>{{ feedbackTime(item.created_at) }}</small>
                    </span>
                    <span class="thread-preview">{{ feedbackPreview(item) }}</span>
                  </span>
                  <t-tag :theme="feedbackStatusTheme(item.status)" variant="light" size="small">{{ feedbackStatusLabel(item.status) }}</t-tag>
                </button>
                <div v-if="!feedbackList.length && !loading.feedback" class="empty-state">暂无反馈</div>
              </div>
              <t-pagination v-model="feedbackQuery.page" v-model:page-size="feedbackQuery.page_size" :total="feedbackTotal" size="small" @change="loadFeedback" />
            </aside>

            <div class="feedback-chat-panel">
              <template v-if="selectedFeedback">
                <div class="chat-head">
                  <div>
                    <h3>{{ selectedFeedback.contact || '小程序用户' }}</h3>
                    <p>用户ID：{{ selectedFeedback.user_id }}</p>
                  </div>
                  <t-space>
                    <t-tag :theme="feedbackStatusTheme(selectedFeedback.status)" variant="light">{{ feedbackStatusLabel(selectedFeedback.status) }}</t-tag>
                    <t-select v-model="selectedFeedback.status" class="short-select">
                      <t-option value="pending" label="待处理" />
                      <t-option value="processing" label="处理中" />
                      <t-option value="resolved" label="已解决" />
                      <t-option value="ignored" label="已忽略" />
                    </t-select>
                  </t-space>
                </div>
                <div class="chat-body">
                  <div class="chat-day">{{ feedbackTime(selectedFeedback.created_at) }}</div>
                  <div class="chat-message user">
                    <div class="bubble">
                      <p>{{ selectedFeedback.content }}</p>
                      <div v-if="selectedFeedback.screenshots?.length" class="chat-images">
                        <a v-for="url in selectedFeedback.screenshots" :key="url" :href="assetUrl(url)" target="_blank" rel="noreferrer">
                          <img :src="assetUrl(url)" alt="反馈截图" />
                        </a>
                      </div>
                    </div>
                  </div>
                  <div v-if="selectedFeedback.admin_reply" class="chat-message admin">
                    <div class="bubble">
                      <p>{{ selectedFeedback.admin_reply }}</p>
                      <small v-if="selectedFeedback.replied_at">{{ feedbackTime(selectedFeedback.replied_at) }}</small>
                    </div>
                  </div>
                </div>
                <div class="chat-reply">
                  <t-textarea v-model="replyDraft" placeholder="输入回复或沟通记录，保存后会作为管理员回复显示在会话中" :autosize="{ minRows: 3, maxRows: 6 }" />
                  <div class="reply-actions">
                    <t-button variant="outline" @click="markFeedbackResolved">标记已解决</t-button>
                    <t-button theme="primary" @click="sendFeedbackReply">发送回复</t-button>
                  </div>
                </div>
              </template>
              <div v-else class="chat-empty">
                <h3>选择一条反馈开始沟通</h3>
                <p>左侧会显示用户最近提交的问题。</p>
              </div>
            </div>
          </section>

          <section v-show="activeMenu === 'system'" class="page-stack two-col">
            <div class="panel">
              <div class="panel-head">
                <div>
                  <h3>解锁阈值</h3>
                  <p>控制各功能需要邀请的人数。</p>
                </div>
              </div>
              <t-form :data="unlockConfig" layout="vertical">
                <t-form-item v-for="item in unlockFields" :key="item.key" :label="item.label">
                  <t-input-number v-model="unlockConfig[item.key]" :min="0" theme="column" />
                </t-form-item>
                <t-button theme="primary" @click="saveUnlockConfig">保存阈值</t-button>
              </t-form>
            </div>
            <div class="panel">
              <div class="panel-head">
                <div>
                  <h3>预留配置</h3>
                  <p>公众号关注区域配置。</p>
                </div>
              </div>
              <t-form :data="reserve.official_account" layout="vertical">
                <t-form-item label="启用公众号">
                  <t-switch v-model="reserve.official_account.enabled" />
                </t-form-item>
                <t-form-item label="公众号名称">
                  <t-input v-model="reserve.official_account.name" />
                </t-form-item>
                <t-form-item label="公众号二维码">
                  <div class="upload-field">
                    <label class="upload-button">
                      <input type="file" accept="image/png,image/jpeg,image/webp,image/gif" @change="uploadQrcode" />
                      选择图片上传
                    </label>
                    <span class="upload-tip">支持 png / jpg / webp / gif</span>
                  </div>
                  <div v-if="reserve.official_account.qrcode_url" class="qrcode-preview">
                    <img :src="reserve.official_account.qrcode_url" alt="公众号二维码预览" />
                    <t-button size="small" variant="text" @click="reserve.official_account.qrcode_url = ''">清空</t-button>
                  </div>
                </t-form-item>
                <t-form-item label="描述">
                  <t-textarea v-model="reserve.official_account.description" />
                </t-form-item>
                <t-button theme="primary" @click="saveReserve">保存预留配置</t-button>
              </t-form>
            </div>
          </section>

          <section v-show="activeMenu === 'sources'" class="page-stack">
            <crud-panel title="脚本 URL 与监听规则" desc="金山文档数据源的 URL、类型、启用开关和独立 cron 监听规则。" button="新增数据源" @add="openSourceDialog()">
              <t-table row-key="id" :data="sources" :columns="sourceColumns" :loading="loading.sources" hover>
                <template #enabled="{ row }">
                  <t-switch :value="row.enabled" @change="(value: unknown) => saveSource({ ...row, enabled: Boolean(value) })" />
                </template>
                <template #actions="{ row }">
                  <t-space>
                    <t-button size="small" variant="outline" @click="openSourceDialog(row)">编辑</t-button>
                    <t-popconfirm content="确认删除这个数据源？" @confirm="deleteSource(row.id)">
                      <t-button size="small" theme="danger" variant="text">删除</t-button>
                    </t-popconfirm>
                  </t-space>
                </template>
              </t-table>
            </crud-panel>
          </section>

          <section v-show="activeMenu === 'mine'" class="page-stack two-col">
            <div class="panel">
              <div class="panel-head">
                <div>
                  <h3>Mine 板块名字</h3>
                  <p>关注公众号、其他优秀小程序板块标题与开关。</p>
                </div>
              </div>
              <t-form layout="vertical">
                <template v-for="section in mineSections" :key="section.section_key">
                  <div class="section-editor">
                    <t-switch v-model="section.enabled" />
                    <t-input v-model="section.title" />
                    <t-input-number v-model="section.sort_order" :min="0" theme="column" />
                    <t-input v-model="section.description" placeholder="板块描述" />
                  </div>
                </template>
                <t-button theme="primary" @click="saveMineSections">保存板块</t-button>
              </t-form>
            </div>
            <crud-panel title="推荐小程序" desc="Mine 页底部优秀小程序入口增删改查。" button="新增小程序" @add="openMineAppDialog()">
              <t-table row-key="id" :data="mineApps" :columns="mineAppColumns" :loading="loading.mine" hover>
                <template #enabled="{ row }">
                  <t-switch :value="row.enabled" @change="(value: unknown) => saveMineApp({ ...row, enabled: Boolean(value) })" />
                </template>
                <template #actions="{ row }">
                  <t-space>
                    <t-button size="small" variant="outline" @click="openMineAppDialog(row)">编辑</t-button>
                    <t-popconfirm content="确认删除这个小程序入口？" @confirm="deleteMineApp(row.id)">
                      <t-button size="small" theme="danger" variant="text">删除</t-button>
                    </t-popconfirm>
                  </t-space>
                </template>
              </t-table>
            </crud-panel>
          </section>
        </t-content>
      </t-layout>
    </t-layout>

    <t-dialog v-model:visible="inviteDialog.visible" header="修改用户邀请人数" width="420px" :confirm-btn="{ content: '保存', theme: 'primary' }" @confirm="saveInviteCount">
      <t-form layout="vertical">
        <t-form-item label="用户">
          <t-input :value="inviteDialog.user?.nickname || inviteDialog.user?.user_id" readonly />
        </t-form-item>
        <t-form-item label="邀请人数">
          <t-input-number v-model="inviteDialog.invite_count" :min="0" theme="column" />
        </t-form-item>
      </t-form>
    </t-dialog>

    <t-dialog v-model:visible="releaseDialog.visible" header="释放邀请登记" width="420px" :confirm-btn="{ content: '释放', theme: 'primary' }" @confirm="releaseInvite">
      <t-form layout="vertical">
        <t-form-item label="功能">
          <t-select v-model="releaseDialog.feature_key">
            <t-option v-for="item in releaseFeatures" :key="item.value" :value="item.value" :label="item.label" />
          </t-select>
        </t-form-item>
      </t-form>
    </t-dialog>

    <t-dialog v-model:visible="bannerDialog.visible" :header="bannerDialog.form.id ? '编辑 Banner' : '新增 Banner'" width="620px" @confirm="saveBanner">
      <t-form :data="bannerDialog.form" layout="vertical">
        <t-form-item label="标题">
          <t-input v-model="bannerDialog.form.title" />
        </t-form-item>
        <t-form-item label="Banner 图片">
          <div class="upload-field">
            <label class="upload-button">
              <input type="file" accept="image/png,image/jpeg,image/webp,image/gif" @change="uploadBannerImage" />
              选择图片上传
            </label>
            <span class="upload-tip">支持 png / jpg / webp / gif</span>
          </div>
          <div v-if="bannerDialog.form.image_url" class="banner-preview">
            <img :src="bannerDialog.form.image_url" alt="Banner 预览" />
            <t-button size="small" variant="text" @click="bannerDialog.form.image_url = ''">清空</t-button>
          </div>
        </t-form-item>
        <t-form-item label="跳转链接">
          <t-input v-model="bannerDialog.form.link_url" />
        </t-form-item>
        <t-form-item label="排序">
          <t-input-number v-model="bannerDialog.form.sort_order" :min="0" theme="column" />
        </t-form-item>
        <t-form-item label="状态">
          <t-select v-model="bannerDialog.form.status">
            <t-option value="active" label="上线" />
            <t-option value="inactive" label="下线" />
          </t-select>
        </t-form-item>
      </t-form>
    </t-dialog>

    <t-dialog v-model:visible="sourceDialog.visible" :header="sourceDialog.form.id ? '编辑数据源' : '新增数据源'" width="660px" @confirm="saveSource(sourceDialog.form)">
      <t-form :data="sourceDialog.form" layout="vertical">
        <t-form-item label="名称">
          <t-input v-model="sourceDialog.form.name" />
        </t-form-item>
        <t-form-item label="金山文档 URL">
          <t-input v-model="sourceDialog.form.url" />
        </t-form-item>
        <t-form-item label="类型">
          <t-select v-model="sourceDialog.form.type">
            <t-option value="anime" label="番剧" />
            <t-option value="anime_4k" label="4K 资源" />
            <t-option value="movie" label="电影" />
          </t-select>
        </t-form-item>
        <t-form-item label="启用监听">
          <t-switch v-model="sourceDialog.form.enabled" />
        </t-form-item>
        <t-form-item label="监听频率">
          <div class="schedule-builder">
            <t-select v-model="sourceSchedule.mode" @change="syncCronFromSchedule">
              <t-option value="minute_interval" label="每隔 N 分钟" />
              <t-option value="daily_at" label="每天固定时间" />
              <t-option value="hour_interval" label="每隔 N 小时" />
              <t-option value="hours_at" label="每天多个整点" />
              <t-option value="custom" label="高级 cron" />
            </t-select>

            <div v-if="sourceSchedule.mode === 'minute_interval'" class="schedule-row">
              <span>每隔</span>
              <t-input-number v-model="sourceSchedule.minuteInterval" :min="1" :max="59" theme="column" @change="syncCronFromSchedule" />
              <span>分钟同步一次</span>
            </div>

            <div v-if="sourceSchedule.mode === 'daily_at'" class="schedule-row">
              <span>每天</span>
              <t-input-number v-model="sourceSchedule.hour" :min="0" :max="23" theme="column" @change="syncCronFromSchedule" />
              <span>点</span>
              <t-input-number v-model="sourceSchedule.minute" :min="0" :max="59" theme="column" @change="syncCronFromSchedule" />
              <span>分同步</span>
            </div>

            <div v-if="sourceSchedule.mode === 'hour_interval'" class="schedule-row">
              <span>从 0 点开始，每隔</span>
              <t-input-number v-model="sourceSchedule.hourInterval" :min="1" :max="23" theme="column" @change="syncCronFromSchedule" />
              <span>小时同步一次</span>
            </div>

            <div v-if="sourceSchedule.mode === 'hours_at'" class="schedule-row">
              <span>在这些小时同步</span>
              <t-input v-model="sourceSchedule.hoursText" placeholder="例如 2,14" @blur="syncCronFromSchedule" />
              <span>分钟</span>
              <t-input-number v-model="sourceSchedule.minute" :min="0" :max="59" theme="column" @change="syncCronFromSchedule" />
            </div>

            <t-input v-model="sourceDialog.form.cron_expression" :readonly="sourceSchedule.mode !== 'custom'" @blur="syncScheduleFromCron" />
            <p class="schedule-preview">{{ scheduleText }}</p>
          </div>
        </t-form-item>
      </t-form>
    </t-dialog>

    <t-dialog v-model:visible="mineAppDialog.visible" :header="mineAppDialog.form.id ? '编辑小程序入口' : '新增小程序入口'" width="620px" @confirm="saveMineApp(mineAppDialog.form)">
      <mine-app-form v-model="mineAppDialog.form" />
    </t-dialog>
  </t-config-provider>
</template>

<script setup lang="ts">
import { computed, defineComponent, h, nextTick, onMounted, reactive, ref, watch } from 'vue';
import axios, { AxiosError } from 'axios';
import * as echarts from 'echarts';
import { MessagePlugin } from 'tdesign-vue-next/esm';
import {
  AppIcon,
  ChartBarIcon,
  DashboardIcon,
  ImageIcon,
  LinkIcon,
  NotificationIcon,
  RefreshIcon,
  SettingIcon,
  UsergroupIcon,
} from 'tdesign-icons-vue-next';

type KeyValue = Record<string, any>;
type AdKey = 'rewarded_video' | 'banner' | 'custom_ad';

const defaultApi = localStorage.getItem('admin_api_base') || '/api';
const apiBase = ref(defaultApi);
const authed = ref(localStorage.getItem('admin_authed') === '1');
const activeMenu = ref('dashboard');
const trendDays = ref(7);
const trendChartRef = ref<HTMLDivElement>();
let trendChart: echarts.ECharts | null = null;

const globalConfig = {
  table: { empty: '暂无数据' },
};

const menuInfo: Record<string, { title: string; desc: string }> = {
  dashboard: { title: '数据看板', desc: '用户增长、记录、邀请和广告收益概览。' },
  users: { title: '用户管理', desc: '查询用户、调整邀请人数、释放邀请登记。' },
  ads: { title: '广告配置', desc: '远程切换广告位 ID、开关广告位、A/B 测试与收益统计。' },
  marquee: { title: '跑马灯配置', desc: '管理首页邀请跑马灯文案和频率。' },
  banners: { title: 'Banner 管理', desc: '首页 Banner 的增删改查和上下线。' },
  feedback: { title: '用户反馈', desc: '查看反馈截图、联系方式和处理沟通记录。' },
  system: { title: '系统配置', desc: '解锁阈值和公众号预留区域配置。' },
  sources: { title: '脚本与监听', desc: '管理抓取 URL、数据类型和每个源的 cron 监听规则。' },
  mine: { title: 'Mine 配置', desc: '配置关注公众号和优秀小程序展示。' },
};
const currentTitle = computed(() => menuInfo[activeMenu.value].title);
const currentDesc = computed(() => menuInfo[activeMenu.value].desc);

const loginForm = reactive({ username: 'admin', password: 'admin123' });
const loading = reactive({ users: false, adStats: false, banners: false, feedback: false, sources: false, mine: false });

const overview = reactive({
  total_users: 0,
  today_new_users: 0,
  total_records: 0,
  today_records: 0,
  total_invites: 0,
  today_invites: 0,
});
const trend = reactive({ labels: [] as string[], values: [] as number[] });
const metricCards = computed(() => [
  { label: '总用户', value: overview.total_users, hint: `今日新增 ${overview.today_new_users}` },
  { label: '总记录', value: overview.total_records, hint: `今日记录 ${overview.today_records}` },
  { label: '总邀请', value: overview.total_invites, hint: `今日邀请 ${overview.today_invites}` },
  { label: '用户转化', value: `${overview.total_users ? Math.round((overview.total_invites / overview.total_users) * 100) : 0}%`, hint: '邀请 / 用户' },
]);

const userQuery = reactive({ page: 1, page_size: 20, keyword: '', status: '', sort_by: '', sort_order: '' });
const users = ref<KeyValue[]>([]);
const usersTotal = ref(0);
const userColumns = [
  { colKey: 'avatar', title: '头像', width: 72 },
  { colKey: 'nickname', title: '昵称', minWidth: 120 },
  { colKey: 'user_id', title: '用户ID', ellipsis: true, minWidth: 220 },
  { colKey: 'invite_count', title: '邀请', width: 90 },
  { colKey: 'continuous_days', title: '连续天数', width: 100 },
  { colKey: 'features', title: '已解锁', minWidth: 180 },
  { colKey: 'status', title: '状态', width: 96 },
  { colKey: 'created_at', title: '创建时间', minWidth: 170, sorter: true },
  { colKey: 'invite_count_sort', title: '邀请人数', width: 120, sorter: true },
  { colKey: 'actions', title: '操作', width: 180, fixed: 'right' },
];
const inviteDialog = reactive({ visible: false, user: null as KeyValue | null, invite_count: 0 });
const releaseDialog = reactive({ visible: false, user: null as KeyValue | null, feature_key: 'sleep' });
const releaseFeatures = [
  { value: 'sleep', label: '睡眠记录' },
  { value: 'water', label: '喝水记录' },
  { value: 'mood', label: '心情记录' },
  { value: 'anime_remind', label: '催更功能' },
  { value: 'anime_preview', label: '影视预览' },
  { value: 'drive', label: '网盘资源' },
];

const adConfig = reactive({
  rewarded_video: { enabled: false, unit_id: '', test_unit_id: '', description: '复制网盘链接前播放激励视频' },
  banner: { enabled: false, unit_id: '', test_unit_id: '', position: 'bottom', description: '首页底部 Banner' },
  custom_ad: { enabled: false, unit_id: '', test_unit_id: '', insert_interval: 3, sort_order: 3, description: '影视列表中插入卡片广告' },
  ab_test: { enabled: false, test_ratio: 0.5 },
});
const adMetas: { key: AdKey; title: string; desc: string }[] = [
  { key: 'rewarded_video', title: '激励视频', desc: '订阅和复制网盘链接前展示。' },
  { key: 'banner', title: 'Banner 广告', desc: '首页 Banner 广告位增删改查由 Banner 管理处理。' },
  { key: 'custom_ad', title: '卡片广告', desc: '影视网盘资源每隔 N 条插入广告卡片。' },
];
const customInsertInterval = computed({
  get: () => adConfig.custom_ad.insert_interval ?? adConfig.custom_ad.sort_order ?? 3,
  set: (value: number) => {
    adConfig.custom_ad.insert_interval = value;
    adConfig.custom_ad.sort_order = value;
  },
});
const abRatioPercent = computed({
  get: () => Math.round((adConfig.ab_test.test_ratio || 0) * 100),
  set: (value: number) => {
    adConfig.ab_test.test_ratio = value / 100;
  },
});
const adStatsRange = ref<string[]>([]);
const adStats = reactive<KeyValue>({
  rewarded_video: { show_count: 0, click_count: 0, estimated_revenue: 0 },
  banner: { show_count: 0, click_count: 0, estimated_revenue: 0 },
  custom_ad: { show_count: 0, click_count: 0, estimated_revenue: 0 },
  total_revenue: 0,
});
const adStatCards = computed(() => [
  statCard('激励视频', adStats.rewarded_video),
  statCard('Banner', adStats.banner),
  statCard('卡片广告', adStats.custom_ad),
  { label: '总收益', value: money(adStats.total_revenue), hint: '预估总收入' },
]);
const userContribution = ref<KeyValue[]>([]);
const contributionColumns = [
  { colKey: 'nickname', title: '用户', minWidth: 140 },
  { colKey: 'user_id', title: '用户ID', ellipsis: true, minWidth: 220 },
  { colKey: 'rewarded_video_views', title: '激励观看', width: 110 },
  { colKey: 'banner_clicks', title: 'Banner点击', width: 110 },
  { colKey: 'custom_ad_clicks', title: '卡片点击', width: 110 },
  { colKey: 'estimated_revenue', title: '贡献收益', width: 120 },
];

const marquee = reactive({ enabled: true, target: 5, text_template: '邀请{target}位好友，解锁网盘资源！当前进度：{current}/{target}', interval: 5000 });
const banners = ref<KeyValue[]>([]);
const bannerColumns = [
  { colKey: 'image_url', title: '图片', width: 96 },
  { colKey: 'title', title: '标题', minWidth: 160 },
  { colKey: 'link_url', title: '跳转链接', ellipsis: true, minWidth: 220 },
  { colKey: 'sort_order', title: '排序', width: 88 },
  { colKey: 'status', title: '上线', width: 90 },
  { colKey: 'created_at', title: '创建时间', minWidth: 140 },
  { colKey: 'actions', title: '操作', width: 150, fixed: 'right' },
];
const bannerDialog = reactive({ visible: false, form: {} as KeyValue });

const feedbackQuery = reactive({ page: 1, page_size: 20, keyword: '', status: '' });
const feedbackList = ref<KeyValue[]>([]);
const feedbackTotal = ref(0);
const selectedFeedback = ref<KeyValue | null>(null);
const replyDraft = ref('');

const unlockConfig = reactive<KeyValue>({ sleep: 1, water: 3, anime_remind: 8, anime_preview: 15, anime_drive: 30 });
const unlockFields = [
  { key: 'sleep', label: '睡眠记录' },
  { key: 'water', label: '喝水记录' },
  { key: 'anime_remind', label: '催更功能' },
  { key: 'anime_preview', label: '影视预览' },
  { key: 'anime_drive', label: '网盘资源' },
];
const reserve = reactive({ official_account: { enabled: true, name: '', qrcode_url: '', description: '' } });

const sources = ref<KeyValue[]>([]);
const sourceColumns = [
  { colKey: 'name', title: '名称', minWidth: 130 },
  { colKey: 'url', title: 'URL', ellipsis: true, minWidth: 260 },
  { colKey: 'type', title: '类型', width: 110 },
  { colKey: 'enabled', title: '启用', width: 90 },
  { colKey: 'cron_expression', title: '监听规则 cron', minWidth: 160 },
  { colKey: 'last_sync_at', title: '最后同步', minWidth: 150 },
  { colKey: 'last_sync_result', title: '同步结果', minWidth: 140 },
  { colKey: 'actions', title: '操作', width: 150, fixed: 'right' },
];
const sourceDialog = reactive({ visible: false, form: {} as KeyValue });
const sourceSchedule = reactive({
  mode: 'minute_interval',
  minuteInterval: 15,
  hourInterval: 6,
  hour: 3,
  minute: 0,
  hoursText: '2,14',
});
const scheduleText = computed(() => describeCron(sourceDialog.form.cron_expression || ''));

const mineApps = ref<KeyValue[]>([]);
const mineSections = ref<KeyValue[]>([
  { section_key: 'official_account', title: '关注公众号', enabled: true, sort_order: 1, description: '发现优质内容，关注感兴趣的号' },
  { section_key: 'mini_programs', title: '更多优秀小程序', enabled: true, sort_order: 2, description: '好用工具和内容推荐' },
]);
const mineAppColumns = [
  { colKey: 'icon', title: '图标', width: 80 },
  { colKey: 'name', title: '名称', minWidth: 140 },
  { colKey: 'app_id', title: 'AppID', ellipsis: true, minWidth: 180 },
  { colKey: 'path', title: '路径', ellipsis: true, minWidth: 160 },
  { colKey: 'sort_order', title: '排序', width: 88 },
  { colKey: 'enabled', title: '启用', width: 90 },
  { colKey: 'actions', title: '操作', width: 150, fixed: 'right' },
];
const mineAppDialog = reactive({ visible: false, form: {} as KeyValue });

const api = axios.create({ timeout: 12000 });
api.interceptors.request.use((config) => {
  config.baseURL = apiBase.value;
  config.headers.Authorization = `Bearer ${localStorage.getItem('admin_token') || 'admin-token'}`;
  return config;
});

function login() {
  if (loginForm.username !== 'admin' || loginForm.password !== 'admin123') {
    MessagePlugin.error('用户名或密码不正确');
    return;
  }
  localStorage.setItem('admin_authed', '1');
  localStorage.setItem('admin_token', 'admin-token');
  authed.value = true;
  nextTick(reloadActive);
}

function logout() {
  localStorage.removeItem('admin_authed');
  authed.value = false;
}

function saveApiBase() {
  localStorage.setItem('admin_api_base', apiBase.value);
  MessagePlugin.success('API 地址已保存');
}

async function request<T>(method: 'get' | 'post' | 'put' | 'delete', url: string, data?: KeyValue): Promise<T | null> {
  try {
    const response = method === 'get' || method === 'delete'
      ? await api[method](url, { params: data })
      : await api[method](url, data);
    const body = response.data;
    if (body?.code && body.code !== 0) throw new Error(body.message || '请求失败');
    return (body?.data ?? body) as T;
  } catch (error) {
    const err = error as AxiosError<{ message?: string }>;
    MessagePlugin.error(err.response?.data?.message || err.message || '请求失败');
    return null;
  }
}

async function loadDashboard() {
  const overviewData = await request<KeyValue>('get', '/admin/stats/overview');
  if (overviewData) Object.assign(overview, overviewData);
  const trendData = await request<KeyValue>('get', '/admin/stats/trend', { days: trendDays.value });
  if (trendData) {
    trend.labels = trendData.labels || [];
    trend.values = trendData.values || [];
  }
  renderTrend();
}

async function loadUsers() {
  loading.users = true;
  const data = await request<KeyValue>('get', '/admin/users', userQuery);
  users.value = sortUsers(data?.list || []);
  usersTotal.value = data?.total || 0;
  loading.users = false;
}

function handleUserSort(sort: KeyValue) {
  const current = Array.isArray(sort) ? sort[0] : sort;
  const sortBy = current?.sortBy || current?.colKey || '';
  const descending = current?.descending;
  const sortOrder = current?.sortOrder || (descending === true ? 'desc' : descending === false ? 'asc' : '');

  userQuery.sort_by = sortBy === 'invite_count_sort' ? 'invite_count' : sortBy;
  userQuery.sort_order = normalizeSortOrder(sortOrder);
  userQuery.page = 1;
  loadUsers();
}

function sortUsers(list: KeyValue[]) {
  if (!userQuery.sort_by || !userQuery.sort_order) return list;
  const key = userQuery.sort_by;
  const direction = userQuery.sort_order === 'desc' ? -1 : 1;
  return [...list].sort((left, right) => {
    const a = key === 'created_at' ? new Date(left.created_at || 0).getTime() : Number(left[key] || 0);
    const b = key === 'created_at' ? new Date(right.created_at || 0).getTime() : Number(right[key] || 0);
    return (a - b) * direction;
  });
}

function normalizeSortOrder(value: unknown) {
  const text = String(value || '').toLowerCase();
  if (text.includes('desc')) return 'desc';
  if (text.includes('asc')) return 'asc';
  return '';
}

async function loadAds() {
  const data = await request<KeyValue>('get', '/admin/ads');
  if (data) {
    Object.assign(adConfig.rewarded_video, data.rewarded_video || {});
    Object.assign(adConfig.banner, data.banner || {});
    Object.assign(adConfig.custom_ad, data.custom_ad || {});
    Object.assign(adConfig.ab_test, data.ab_test || {});
    customInsertInterval.value = data.custom_ad?.insert_interval ?? data.custom_ad?.sort_order ?? customInsertInterval.value;
  }
  await loadAdStats();
}

async function saveAds() {
  const payload = JSON.parse(JSON.stringify(adConfig));
  payload.custom_ad.insert_interval = customInsertInterval.value;
  payload.custom_ad.sort_order = customInsertInterval.value;
  const ok = await request('put', '/admin/ads', payload);
  if (ok !== null) MessagePlugin.success('广告配置已保存');
}

async function loadAdStats() {
  loading.adStats = true;
  const params: KeyValue = {};
  if (adStatsRange.value?.length === 2) {
    params.start_date = adStatsRange.value[0];
    params.end_date = adStatsRange.value[1];
  }
  const stats = await request<KeyValue>('get', '/admin/ads/stats', params);
  if (stats) Object.assign(adStats, stats);
  const usersData = await request<KeyValue>('get', '/admin/ads/user-contribution', { page: 1, page_size: 50 });
  userContribution.value = usersData?.list || [];
  loading.adStats = false;
}

async function loadMarquee() {
  const data = await request<KeyValue>('get', '/admin/marquee');
  if (data) Object.assign(marquee, data);
}

async function saveMarquee() {
  const ok = await request('put', '/admin/marquee', marquee);
  if (ok !== null) MessagePlugin.success('跑马灯配置已保存');
}

async function loadBanners() {
  loading.banners = true;
  const data = await request<KeyValue>('get', '/admin/banners');
  banners.value = data?.list || [];
  loading.banners = false;
}

async function saveBanner() {
  const form = bannerDialog.form;
  const ok = form.id ? await request('put', `/admin/banners/${form.id}`, form) : await request('post', '/admin/banners', form);
  if (ok !== null) {
    bannerDialog.visible = false;
    MessagePlugin.success('Banner 已保存');
    loadBanners();
  }
}

async function uploadBannerImage(event: Event) {
  const input = event.target as HTMLInputElement;
  const file = input.files?.[0];
  if (!file) return;
  const form = new FormData();
  form.append('file', file);
  try {
    const response = await api.post('/admin/upload/banner', form, {
      headers: { 'Content-Type': 'multipart/form-data' },
    });
    const body = response.data;
    if (body?.code && body.code !== 0) throw new Error(body.message || '上传失败');
    const url = body?.data?.url || body?.data?.image_url;
    if (!url) throw new Error('上传接口未返回图片地址');
    bannerDialog.form.image_url = url;
    MessagePlugin.success('Banner 图片已上传');
  } catch (error) {
    const err = error as AxiosError<{ message?: string }>;
    MessagePlugin.error(err.response?.data?.message || err.message || 'Banner 图片上传失败');
  } finally {
    input.value = '';
  }
}

async function deleteBanner(id: number) {
  const ok = await request('delete', `/admin/banners/${id}`);
  if (ok !== null) {
    MessagePlugin.success('Banner 已删除');
    loadBanners();
  }
}

async function toggleBanner(row: KeyValue, active: boolean) {
  await request('post', `/admin/banners/${row.id}/toggle`, { status: active ? 'active' : 'inactive' });
  row.status = active ? 'active' : 'inactive';
}


async function loadFeedback() {
  loading.feedback = true;
  const data = await request<KeyValue>('get', '/admin/feedback', feedbackQuery);
  feedbackList.value = data?.list || [];
  feedbackTotal.value = data?.total || 0;
  if (selectedFeedback.value) {
    const current = feedbackList.value.find((item) => item.id === selectedFeedback.value?.id);
    if (current) selectFeedback(current);
    else selectFeedback(feedbackList.value[0] || null);
  } else {
    selectFeedback(feedbackList.value[0] || null);
  }
  loading.feedback = false;
}

function selectFeedback(row: KeyValue | null) {
  selectedFeedback.value = row ? { ...row } : null;
  replyDraft.value = row?.admin_reply || '';
}

async function sendFeedbackReply() {
  if (!selectedFeedback.value) return;
  const ok = await request<KeyValue>('put', `/admin/feedback/${selectedFeedback.value.id}`, {
    status: selectedFeedback.value.status || 'processing',
    admin_reply: replyDraft.value || '',
  });
  if (ok) {
    selectedFeedback.value = ok;
    replyDraft.value = ok.admin_reply || '';
    MessagePlugin.success('回复已保存');
    await loadFeedback();
  }
}

async function markFeedbackResolved() {
  if (!selectedFeedback.value) return;
  selectedFeedback.value.status = 'resolved';
  await sendFeedbackReply();
}

function feedbackPreview(item: KeyValue) {
  if (item.admin_reply) return `已回复：${item.admin_reply}`;
  return item.content || '图片反馈';
}

function feedbackTime(value: string) {
  if (!value) return '';
  const date = new Date(value);
  if (Number.isNaN(date.getTime())) return value;
  return date.toLocaleString('zh-CN', { month: '2-digit', day: '2-digit', hour: '2-digit', minute: '2-digit' });
}

function feedbackStatusLabel(value: string) {
  return ({ pending: '待处理', processing: '处理中', resolved: '已解决', ignored: '已忽略' } as Record<string, string>)[value] || value || '待处理';
}

function feedbackStatusTheme(value: string) {
  if (value === 'resolved') return 'success';
  if (value === 'processing') return 'primary';
  if (value === 'ignored') return 'default';
  return 'warning';
}

function assetUrl(url: string) {
  if (!url) return '';
  if (/^https?:\/\//.test(url)) return url;
  const base = apiBase.value.replace(/\/api\/?$/, '');
  return `${base}${url.startsWith('/') ? url : `/${url}`}`;
}

async function loadSystem() {
  const unlock = await request<KeyValue>('get', '/admin/config/unlock');
  if (unlock) Object.assign(unlockConfig, unlock);
  const reserveData = await request<KeyValue>('get', '/admin/reserve');
  if (reserveData?.official_account) Object.assign(reserve.official_account, reserveData.official_account);
}

async function saveUnlockConfig() {
  const ok = await request('put', '/admin/config/unlock', unlockConfig);
  if (ok !== null) MessagePlugin.success('系统阈值已保存');
}

async function saveReserve() {
  const ok = await request('put', '/admin/reserve', reserve);
  if (ok !== null) MessagePlugin.success('预留配置已保存');
}

async function uploadQrcode(event: Event) {
  const input = event.target as HTMLInputElement;
  const file = input.files?.[0];
  if (!file) return;
  const form = new FormData();
  form.append('file', file);
  try {
    const response = await api.post('/admin/upload/qrcode', form, {
      headers: { 'Content-Type': 'multipart/form-data' },
    });
    const body = response.data;
    if (body?.code && body.code !== 0) throw new Error(body.message || '上传失败');
    const url = body?.data?.url || body?.data?.qrcode_url;
    if (!url) throw new Error('上传接口未返回图片地址');
    reserve.official_account.qrcode_url = url;
    MessagePlugin.success('二维码已上传');
  } catch (error) {
    const err = error as AxiosError<{ message?: string }>;
    MessagePlugin.error(err.response?.data?.message || err.message || '二维码上传失败');
  } finally {
    input.value = '';
  }
}

async function loadSources() {
  loading.sources = true;
  const data = await request<KeyValue>('get', '/admin/kdocs/sources');
  sources.value = data?.list || [];
  loading.sources = false;
}

async function saveSource(form: KeyValue) {
  const ok = form.id ? await request('put', `/admin/kdocs/sources/${form.id}`, form) : await request('post', '/admin/kdocs/sources', form);
  if (ok !== null) {
    sourceDialog.visible = false;
    MessagePlugin.success('数据源已保存');
    loadSources();
  }
}

async function deleteSource(id: number) {
  const ok = await request('delete', `/admin/kdocs/sources/${id}`);
  if (ok !== null) {
    MessagePlugin.success('数据源已删除');
    loadSources();
  }
}

async function loadMine() {
  loading.mine = true;
  const apps = await request<KeyValue>('get', '/admin/mine-apps');
  mineApps.value = apps?.list || [];
  const reservePublic = await request<KeyValue>('get', '/config/reserve');
  if (reservePublic?.sections?.length) mineSections.value = reservePublic.sections;
  loading.mine = false;
}

async function saveMineSections() {
  const ok = await request('put', '/admin/reserve', {
    official_account: reserve.official_account,
    sections: mineSections.value,
  });
  if (ok !== null) MessagePlugin.success('Mine 板块已保存');
}

async function saveMineApp(form: KeyValue) {
  const ok = form.id ? await request('put', `/admin/mine-apps/${form.id}`, form) : await request('post', '/admin/mine-apps', form);
  if (ok !== null) {
    mineAppDialog.visible = false;
    MessagePlugin.success('小程序入口已保存');
    loadMine();
  }
}

async function deleteMineApp(id: number) {
  const ok = await request('delete', `/admin/mine-apps/${id}`);
  if (ok !== null) {
    MessagePlugin.success('小程序入口已删除');
    loadMine();
  }
}

function openInviteDialog(row: KeyValue) {
  inviteDialog.user = row;
  inviteDialog.invite_count = row.invite_count || 0;
  inviteDialog.visible = true;
}

async function saveInviteCount() {
  if (!inviteDialog.user) return;
  const ok = await request('put', `/admin/users/${inviteDialog.user.user_id}/invite-count`, { invite_count: inviteDialog.invite_count });
  if (ok !== null) {
    inviteDialog.visible = false;
    MessagePlugin.success('邀请人数已更新');
    loadUsers();
  }
}

function openReleaseDialog(row: KeyValue) {
  releaseDialog.user = row;
  releaseDialog.feature_key = 'sleep';
  releaseDialog.visible = true;
}

async function releaseInvite() {
  if (!releaseDialog.user) return;
  const ok = await request('post', `/admin/users/${releaseDialog.user.user_id}/release-invite`, { feature_key: releaseDialog.feature_key });
  if (ok !== null) {
    releaseDialog.visible = false;
    MessagePlugin.success('邀请登记已释放');
    loadUsers();
  }
}

function openBannerDialog(row?: KeyValue) {
  bannerDialog.form = row ? { ...row } : { title: '', image_url: '', link_url: '', sort_order: 1, status: 'active' };
  bannerDialog.visible = true;
}

function openSourceDialog(row?: KeyValue) {
  sourceDialog.form = row ? { ...row } : { name: '', url: '', type: 'anime', enabled: true, cron_expression: '0 2,14 * * *' };
  syncScheduleFromCron();
  sourceDialog.visible = true;
}

function openMineAppDialog(row?: KeyValue) {
  mineAppDialog.form = row ? { ...row } : { name: '', app_id: '', path: '/pages/index', icon: '', sort_order: 1, enabled: true };
  mineAppDialog.visible = true;
}

function reloadActive() {
  const loaders: Record<string, () => void | Promise<void>> = {
    dashboard: loadDashboard,
    users: loadUsers,
    ads: loadAds,
    marquee: loadMarquee,
    banners: loadBanners,
    feedback: loadFeedback,
    system: loadSystem,
    sources: loadSources,
    mine: loadMine,
  };
  loaders[activeMenu.value]?.();
}

function renderTrend() {
  nextTick(() => {
    if (!trendChartRef.value) return;
    trendChart ||= echarts.init(trendChartRef.value);
    trendChart.setOption({
      tooltip: { trigger: 'axis' },
      grid: { top: 28, right: 24, bottom: 32, left: 48 },
      xAxis: { type: 'category', data: trend.labels, boundaryGap: false },
      yAxis: { type: 'value' },
      series: [{ name: '新增用户', type: 'line', smooth: true, areaStyle: {}, data: trend.values, color: '#0066ff' }],
    });
  });
}

function statCard(label: string, data: KeyValue) {
  return { label, value: money(data.estimated_revenue || 0), hint: `曝光 ${data.show_count || 0} / 点击 ${data.click_count || 0}` };
}

function money(value: number) {
  return `¥${Number(value || 0).toFixed(2)}`;
}

function looksLikeUrl(value?: string) {
  return !!value && /^https?:\/\//.test(value);
}

function statusLabel(value: string) {
  return ({ active: '活跃', inactive: '不活跃', churned: '流失' } as Record<string, string>)[value] || value || '未知';
}

function statusTheme(value: string) {
  return value === 'active' ? 'success' : value === 'churned' ? 'danger' : 'warning';
}

watch(activeMenu, reloadActive);
onMounted(() => {
  if (authed.value) reloadActive();
  window.addEventListener('resize', () => trendChart?.resize());
});

const CrudPanel = defineComponent({
  props: { title: String, desc: String, button: String },
  emits: ['add'],
  setup(props, { slots, emit }) {
    return () => h('div', { class: 'panel' }, [
      h('div', { class: 'panel-head' }, [
        h('div', [h('h3', props.title), h('p', props.desc)]),
        h('button', { class: 'native-primary', onClick: () => emit('add') }, props.button),
      ]),
      slots.default?.(),
    ]);
  },
});

const MineAppForm = defineCrudForm([
  ['name', '名称', 'input'],
  ['app_id', '小程序 AppID', 'input'],
  ['path', '跳转路径', 'input'],
  ['icon', '图标', 'input'],
  ['sort_order', '排序', 'number'],
  ['enabled', '启用', 'switch'],
]);

function defineCrudForm(fields: [string, string, 'input' | 'number' | 'switch'][]) {
  return defineComponent({
    props: { modelValue: { type: Object, required: true } },
    emits: ['update:modelValue'],
    setup(props) {
      return () => h('div', { class: 'dialog-form' }, fields.map(([key, label, type]) => h('label', { class: 'field-row' }, [
        h('span', label),
        type === 'switch'
          ? h('input', { type: 'checkbox', checked: props.modelValue[key], onChange: (event: Event) => props.modelValue[key] = (event.target as HTMLInputElement).checked })
          : h('input', {
              type: type === 'number' ? 'number' : 'text',
              value: props.modelValue[key] ?? '',
              onInput: (event: Event) => props.modelValue[key] = type === 'number' ? Number((event.target as HTMLInputElement).value) : (event.target as HTMLInputElement).value,
            }),
      ])));
    },
  });
}

function syncCronFromSchedule() {
  const minute = clampInt(sourceSchedule.minute, 0, 59, 0);
  if (sourceSchedule.mode === 'minute_interval') {
    sourceDialog.form.cron_expression = `*/${clampInt(sourceSchedule.minuteInterval, 1, 59, 15)} * * * *`;
  } else if (sourceSchedule.mode === 'daily_at') {
    sourceDialog.form.cron_expression = `${minute} ${clampInt(sourceSchedule.hour, 0, 23, 3)} * * *`;
  } else if (sourceSchedule.mode === 'hour_interval') {
    sourceDialog.form.cron_expression = `${minute} */${clampInt(sourceSchedule.hourInterval, 1, 23, 6)} * * *`;
  } else if (sourceSchedule.mode === 'hours_at') {
    const hours = normalizeHours(sourceSchedule.hoursText);
    sourceSchedule.hoursText = hours || '2,14';
    sourceDialog.form.cron_expression = `${minute} ${sourceSchedule.hoursText} * * *`;
  }
}

function syncScheduleFromCron() {
  const cron = String(sourceDialog.form.cron_expression || '').trim();
  const [minute = '*', hour = '*'] = cron.split(/\s+/);
  if (/^\*\/\d+$/.test(minute) && hour === '*') {
    sourceSchedule.mode = 'minute_interval';
    sourceSchedule.minuteInterval = Number(minute.slice(2));
  } else if (/^\d+$/.test(minute) && /^\*\/\d+$/.test(hour)) {
    sourceSchedule.mode = 'hour_interval';
    sourceSchedule.minute = Number(minute);
    sourceSchedule.hourInterval = Number(hour.slice(2));
  } else if (/^\d+$/.test(minute) && /^\d+$/.test(hour)) {
    sourceSchedule.mode = 'daily_at';
    sourceSchedule.minute = Number(minute);
    sourceSchedule.hour = Number(hour);
  } else if (/^\d+$/.test(minute) && /^(\d+,)+\d+$/.test(hour)) {
    sourceSchedule.mode = 'hours_at';
    sourceSchedule.minute = Number(minute);
    sourceSchedule.hoursText = hour;
  } else {
    sourceSchedule.mode = 'custom';
  }
}

function describeCron(cron: string) {
  const [minute = '*', hour = '*'] = String(cron || '').trim().split(/\s+/);
  if (/^\*\/\d+$/.test(minute) && hour === '*') return `当前规则：每隔 ${minute.slice(2)} 分钟同步一次`;
  if (/^\d+$/.test(minute) && /^\*\/\d+$/.test(hour)) return `当前规则：每隔 ${hour.slice(2)} 小时，在第 ${minute} 分钟同步`;
  if (/^\d+$/.test(minute) && /^\d+$/.test(hour)) return `当前规则：每天 ${pad(hour)}:${pad(minute)} 同步`;
  if (/^\d+$/.test(minute) && /^(\d+,)+\d+$/.test(hour)) return `当前规则：每天 ${hour.split(',').map((item) => `${pad(item)}:${pad(minute)}`).join('、')} 同步`;
  if (cron) return `当前规则：${cron}`;
  return '当前规则：未设置';
}

function normalizeHours(value: string) {
  return String(value || '')
    .split(',')
    .map((item) => Number(item.trim()))
    .filter((item) => Number.isInteger(item) && item >= 0 && item <= 23)
    .filter((item, index, list) => list.indexOf(item) === index)
    .sort((a, b) => a - b)
    .join(',');
}

function clampInt(value: unknown, min: number, max: number, fallback: number) {
  const number = Number(value);
  if (!Number.isInteger(number)) return fallback;
  return Math.min(max, Math.max(min, number));
}

function pad(value: string | number) {
  return String(value).padStart(2, '0');
}
</script>

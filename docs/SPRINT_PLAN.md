# MakerLab Platform - Detailed Sprint & Task Document

## Executive Summary
MakerLab is a comprehensive platform for craft makers (soap, candle, lotion, bath & body products) that provides recipe calculators, business management tools, and community features. This document outlines 12 sprints (2-week cycles) covering Phase 1 MVP development with strict TDD methodology.

## Table of Contents
1. [Development Methodology](#development-methodology)
2. [Sprint Overview](#sprint-overview)
3. [Sprint Details](#sprint-details)
4. [Database Migration Strategy](#database-migration-strategy)
5. [API Design Standards](#api-design-standards)
6. [Performance Requirements](#performance-requirements)
7. [Security Requirements](#security-requirements)
8. [Accessibility Requirements](#accessibility-requirements)
9. [Quality Assurance Process](#quality-assurance-process)
10. [Risk Mitigation](#risk-mitigation)
11. [Success Metrics](#success-metrics)
12. [Next Steps After MVP](#next-steps-after-mvp)

## Development Methodology

### Test-Driven Development (TDD) Core Principles

#### 1. Red-Green-Refactor Cycle
- **Red Phase**: Write failing tests first
- **Green Phase**: Implement minimal code to pass tests
- **Refactor Phase**: Improve code quality while keeping tests green

#### 2. Test Categories
- **Unit Tests**: Model logic, calculations, utilities
- **Feature Tests**: User journeys, API endpoints
- **Browser Tests**: Livewire components, UI interactions

#### 3. Test Coverage Requirements
- Minimum 90% code coverage for business logic
- 100% coverage for calculator algorithms
- All user stories must have acceptance tests

#### 4. TDD Rules for MakerLab
- **NEVER modify tests** unless requirements fundamentally change
- **Tests are specifications** - they define the expected behavior
- **Write tests first** - before any implementation
- **One test at a time** - don't write multiple tests before implementation
- **Minimal implementation** - only write code to pass the current failing test

## Sprint Overview

### Phase 1: Foundation & MVP (Months 1-3)
- **Sprint 1-2**: Enhanced Authentication & User Profiles
- **Sprint 3-4**: Soap Calculator Implementation  
- **Sprint 5-6**: Candle & Lotion Calculators
- **Sprint 7-8**: Recipe Management System
- **Sprint 9-10**: Mobile PWA & Offline Support
- **Sprint 11-12**: Analytics, Help System & MVP Polish

### Phase 2: Business Features (Months 4-6)
- Batch production tracking
- Inventory management
- Cost analysis & pricing
- Label generation
- Advanced recipe features
- Educational content

### Phase 3: Community & Marketplace (Months 7-9)
- Recipe marketplace
- Community forums
- Challenges & events
- Advanced business tools
- Team collaboration

### Phase 4: Scale & Optimize (Months 10-12)
- AI & automation
- Integration ecosystem
- Advanced analytics
- Mobile app launch
- International features
- Education platform

---

## Sprint Details

## SPRINT 1: Enhanced Authentication & User Profiles (Week 1-2)

### Sprint Goal
Enhance existing Laravel authentication with social login, user personas, and comprehensive profile management.

### User Stories & Test Requirements

#### Story 1.1: Social Authentication
**As a** new user  
**I want to** sign up using my Google/Facebook/Apple account  
**So that** I can quickly create an account without another password

**Acceptance Tests Required:**
```php
// tests/Feature/Auth/SocialAuthenticationTest.php

test('displays social login buttons on registration page', function () {
    $response = $this->get('/register');
    
    $response->assertSee('Continue with Google');
    $response->assertSee('Continue with Facebook');
    $response->assertSee('Continue with Apple');
});

test('redirects to Google OAuth when Google button clicked', function () {
    $response = $this->get('/auth/google');
    
    $response->assertRedirect();
    $response->assertRedirectContains('accounts.google.com/oauth');
});

test('creates new user from Google OAuth callback', function () {
    $this->mockSocialiteUser('google', [
        'email' => 'newuser@example.com',
        'name' => 'New User',
        'id' => 'google-123'
    ]);
    
    $response = $this->get('/auth/google/callback');
    
    $this->assertDatabaseHas('users', [
        'email' => 'newuser@example.com',
        'name' => 'New User'
    ]);
    
    $this->assertDatabaseHas('social_logins', [
        'provider' => 'google',
        'provider_id' => 'google-123'
    ]);
    
    $response->assertRedirect('/onboarding/persona');
});

test('links existing account when email matches', function () {
    $user = User::factory()->create(['email' => 'existing@example.com']);
    
    $this->mockSocialiteUser('google', [
        'email' => 'existing@example.com',
        'id' => 'google-456'
    ]);
    
    $response = $this->get('/auth/google/callback');
    
    $this->assertDatabaseHas('social_logins', [
        'user_id' => $user->id,
        'provider' => 'google',
        'provider_id' => 'google-456'
    ]);
});

test('handles OAuth cancellation gracefully', function () {
    $response = $this->get('/auth/google/callback?error=access_denied');
    
    $response->assertRedirect('/login');
    $response->assertSessionHas('error', 'Authentication was cancelled.');
});

test('validates and sanitizes OAuth provider data', function () {
    $this->mockSocialiteUser('google', [
        'email' => 'test@<script>alert(1)</script>example.com',
        'name' => '<script>alert("XSS")</script>User',
        'id' => 'google-789'
    ]);
    
    $response = $this->get('/auth/google/callback');
    
    $this->assertDatabaseMissing('users', [
        'name' => '<script>alert("XSS")</script>User'
    ]);
});
```

**Implementation Tasks:**
1. Install and configure Laravel Socialite package
2. Add OAuth credentials to services.php config
3. Create social_logins migration
4. Update Register.php Livewire component with social buttons
5. Implement SocialAuthController with provider callbacks
6. Add social account linking logic to User model
7. Handle edge cases (email conflicts, cancellation, errors)

#### Story 1.2: User Persona Selection
**As a** new user  
**I want to** select my crafter persona during onboarding  
**So that** the platform can customize my experience

**Acceptance Tests Required:**
```php
// tests/Feature/Onboarding/PersonaSelectionTest.php

test('shows persona selection after email verification', function () {
    $user = User::factory()->unverified()->create();
    
    $this->actingAs($user);
    
    // Verify email
    $verificationUrl = URL::temporarySignedRoute(
        'verification.verify',
        now()->addMinutes(60),
        ['id' => $user->id, 'hash' => sha1($user->email)]
    );
    
    $response = $this->get($verificationUrl);
    
    $response->assertRedirect('/onboarding/persona');
});

test('displays all 5 persona options with descriptions', function () {
    $user = User::factory()->create(['persona' => null]);
    
    $response = $this->actingAs($user)->get('/onboarding/persona');
    
    $response->assertSee('Margaret - Methodical Hobbyist');
    $response->assertSee('Jason - Scaling Entrepreneur');
    $response->assertSee('Sofia - Natural Purist');
    $response->assertSee('David - Perfectionist');
    $response->assertSee('Jennifer - Family Crafter');
    
    // Check descriptions are present
    $response->assertSee('Enjoys the therapeutic process');
    $response->assertSee('Ready to scale their craft business');
    $response->assertSee('Committed to natural and organic');
    $response->assertSee('Obsessed with perfect formulations');
    $response->assertSee('Makes crafting a family activity');
});

test('saves selected persona to user profile', function () {
    $user = User::factory()->create(['persona' => null]);
    
    Livewire::actingAs($user)
        ->test(PersonaSelector::class)
        ->set('selectedPersona', 'methodical_hobbyist')
        ->call('savePersona');
    
    $this->assertDatabaseHas('users', [
        'id' => $user->id,
        'persona' => 'methodical_hobbyist'
    ]);
});

test('redirects to persona-specific dashboard', function () {
    $user = User::factory()->create(['persona' => null]);
    
    Livewire::actingAs($user)
        ->test(PersonaSelector::class)
        ->set('selectedPersona', 'scaling_entrepreneur')
        ->call('savePersona')
        ->assertRedirect('/dashboard/entrepreneur');
});

test('allows changing persona in settings', function () {
    $user = User::factory()->create(['persona' => 'methodical_hobbyist']);
    
    Livewire::actingAs($user)
        ->test(Settings\PersonaSettings::class)
        ->assertSet('currentPersona', 'methodical_hobbyist')
        ->set('currentPersona', 'natural_purist')
        ->call('updatePersona')
        ->assertHasNoErrors();
    
    $this->assertDatabaseHas('users', [
        'id' => $user->id,
        'persona' => 'natural_purist'
    ]);
});
```

**Test Data Fixtures:**
```php
// database/seeders/PersonaSeeder.php
class PersonaSeeder extends Seeder
{
    public function run(): void
    {
        $personas = [
            [
                'key' => 'methodical_hobbyist',
                'name' => 'Margaret - Methodical Hobbyist',
                'description' => 'Enjoys the therapeutic process of crafting. Values organization and documentation.',
                'features' => ['recipe organization', 'batch tracking', 'photo documentation'],
                'icon' => 'book-open',
            ],
            [
                'key' => 'scaling_entrepreneur',
                'name' => 'Jason - Scaling Entrepreneur',
                'description' => 'Ready to scale their craft business. Focuses on efficiency and profitability.',
                'features' => ['cost calculator', 'inventory management', 'sales tracking'],
                'icon' => 'trending-up',
            ],
            [
                'key' => 'natural_purist',
                'name' => 'Sofia - Natural Purist',
                'description' => 'Committed to natural and organic ingredients. Values sustainability.',
                'features' => ['ingredient filters', 'organic badges', 'allergen warnings'],
                'icon' => 'leaf',
            ],
            [
                'key' => 'perfectionist',
                'name' => 'David - Perfectionist',
                'description' => 'Obsessed with perfect formulations. Demands precision and analysis.',
                'features' => ['precise measurements', 'variation testing', 'detailed analytics'],
                'icon' => 'target',
            ],
            [
                'key' => 'family_crafter',
                'name' => 'Jennifer - Family Crafter',
                'description' => 'Makes crafting a family activity. Prioritizes safety and simplicity.',
                'features' => ['kid-safe markers', 'simple instructions', 'visual guides'],
                'icon' => 'users',
            ],
        ];
        
        foreach ($personas as $persona) {
            DB::table('personas')->insert($persona);
        }
    }
}
```

#### Story 1.3: Enhanced User Profile
**As a** registered user  
**I want to** complete my profile with craft interests and experience  
**So that** I receive relevant content and features

**Acceptance Tests Required:**
```php
// tests/Feature/Profile/ProfileCompletionTest.php

test('displays profile completion progress', function () {
    $user = User::factory()->create([
        'persona' => null,
        'experience_level' => null,
    ]);
    
    $response = $this->actingAs($user)->get('/settings/profile');
    
    $response->assertSee('Profile Completion: 40%');
    $response->assertSee('Complete your profile to unlock all features');
});

test('validates experience level selection', function () {
    $user = User::factory()->create();
    
    Livewire::actingAs($user)
        ->test(Settings\Profile::class)
        ->set('experienceLevel', 'invalid')
        ->call('save')
        ->assertHasErrors(['experienceLevel' => 'in']);
    
    Livewire::actingAs($user)
        ->test(Settings\Profile::class)
        ->set('experienceLevel', 'beginner')
        ->call('save')
        ->assertHasNoErrors();
});

test('saves multiple craft type selections', function () {
    $user = User::factory()->create();
    
    Livewire::actingAs($user)
        ->test(Settings\Profile::class)
        ->set('selectedCrafts', ['soap_making', 'candle_making', 'lotion_making'])
        ->call('save');
    
    $this->assertDatabaseHas('user_craft_interests', [
        'user_id' => $user->id,
        'craft_type' => 'soap_making'
    ]);
    
    $this->assertDatabaseHas('user_craft_interests', [
        'user_id' => $user->id,
        'craft_type' => 'candle_making'
    ]);
    
    $this->assertEquals(3, $user->craftInterests()->count());
});

test('uploads and resizes profile photo', function () {
    Storage::fake('public');
    
    $user = User::factory()->create();
    $file = UploadedFile::fake()->image('avatar.jpg', 1000, 1000);
    
    Livewire::actingAs($user)
        ->test(Settings\Profile::class)
        ->set('photo', $file)
        ->call('save');
    
    Storage::disk('public')->assertExists($user->fresh()->profile_photo_path);
    
    // Verify image was resized
    $uploadedPath = $user->fresh()->profile_photo_path;
    $image = Image::make(Storage::disk('public')->get($uploadedPath));
    
    $this->assertEquals(200, $image->width());
    $this->assertEquals(200, $image->height());
});

test('calculates profile completion percentage', function () {
    $user = User::factory()->create([
        'name' => 'Test User',           // 20%
        'email' => 'test@example.com',   // 20%
        'persona' => null,                // 0%
        'experience_level' => null,       // 0%
        'bio' => null,                    // 0%
    ]);
    
    $this->assertEquals(40, $user->profileCompletionPercentage());
    
    $user->update([
        'persona' => 'methodical_hobbyist',  // +20%
        'experience_level' => 'intermediate', // +20%
    ]);
    
    $this->assertEquals(80, $user->profileCompletionPercentage());
    
    $user->update(['bio' => 'I love making soap!']); // +20%
    
    $this->assertEquals(100, $user->profileCompletionPercentage());
});

test('shows completion incentive messages', function () {
    $user = User::factory()->create(['persona' => null]);
    
    $response = $this->actingAs($user)->get('/dashboard');
    
    $response->assertSee('Complete your profile to unlock unlimited recipe storage');
    $response->assertSee('Add your persona to get personalized recommendations');
});
```

### Technical Requirements

#### Database Migrations Required
```php
// database/migrations/2024_01_01_000001_add_persona_to_users_table.php
Schema::table('users', function (Blueprint $table) {
    $table->string('persona')->nullable()->after('email');
    $table->enum('experience_level', ['beginner', 'intermediate', 'advanced', 'expert'])
          ->nullable()->after('persona');
    $table->string('profile_photo_path')->nullable();
    $table->text('bio')->nullable();
    $table->boolean('onboarding_completed')->default(false);
    $table->timestamp('onboarding_completed_at')->nullable();
    
    $table->index('persona');
});

// database/migrations/2024_01_01_000002_create_social_logins_table.php
Schema::create('social_logins', function (Blueprint $table) {
    $table->id();
    $table->foreignId('user_id')->constrained()->cascadeOnDelete();
    $table->string('provider'); // google, facebook, apple
    $table->string('provider_id');
    $table->string('provider_token', 1000)->nullable();
    $table->string('provider_refresh_token', 1000)->nullable();
    $table->timestamps();
    
    $table->unique(['provider', 'provider_id']);
    $table->index(['user_id', 'provider']);
});

// database/migrations/2024_01_01_000003_create_craft_interests_table.php
Schema::create('craft_interests', function (Blueprint $table) {
    $table->id();
    $table->string('name');
    $table->string('slug')->unique();
    $table->string('category'); // soap, candle, lotion, bath_body
    $table->string('icon')->nullable();
    $table->text('description')->nullable();
    $table->integer('order')->default(0);
    $table->timestamps();
    
    $table->index('category');
});

// database/migrations/2024_01_01_000004_create_user_craft_interests_table.php
Schema::create('user_craft_interests', function (Blueprint $table) {
    $table->id();
    $table->foreignId('user_id')->constrained()->cascadeOnDelete();
    $table->foreignId('craft_interest_id')->constrained()->cascadeOnDelete();
    $table->timestamps();
    
    $table->unique(['user_id', 'craft_interest_id']);
});
```

#### Models & Relationships
```php
// app/Models/User.php additions
class User extends Authenticatable
{
    protected $fillable = [
        'name',
        'email',
        'password',
        'persona',
        'experience_level',
        'profile_photo_path',
        'bio',
        'onboarding_completed',
        'onboarding_completed_at',
    ];
    
    protected $casts = [
        'onboarding_completed' => 'boolean',
        'onboarding_completed_at' => 'datetime',
    ];
    
    public function socialLogins(): HasMany
    {
        return $this->hasMany(SocialLogin::class);
    }
    
    public function craftInterests(): BelongsToMany
    {
        return $this->belongsToMany(CraftInterest::class, 'user_craft_interests')
                    ->withTimestamps();
    }
    
    public function hasSocialLogin(string $provider): bool
    {
        return $this->socialLogins()->where('provider', $provider)->exists();
    }
    
    public function profileCompletionPercentage(): int
    {
        $fields = [
            'name' => 20,
            'email' => 20,
            'persona' => 20,
            'experience_level' => 20,
            'bio' => 20,
        ];
        
        $completed = 0;
        
        foreach ($fields as $field => $value) {
            if (!empty($this->$field)) {
                $completed += $value;
            }
        }
        
        return $completed;
    }
    
    public function isProfileComplete(): bool
    {
        return $this->profileCompletionPercentage() === 100;
    }
}

// app/Models/SocialLogin.php
class SocialLogin extends Model
{
    protected $fillable = [
        'user_id',
        'provider',
        'provider_id',
        'provider_token',
        'provider_refresh_token',
    ];
    
    protected $hidden = [
        'provider_token',
        'provider_refresh_token',
    ];
    
    public function user(): BelongsTo
    {
        return $this->belongsTo(User::class);
    }
}

// app/Models/CraftInterest.php
class CraftInterest extends Model
{
    protected $fillable = [
        'name',
        'slug',
        'category',
        'icon',
        'description',
        'order',
    ];
    
    public function users(): BelongsToMany
    {
        return $this->belongsToMany(User::class, 'user_craft_interests')
                    ->withTimestamps();
    }
    
    public function scopeByCategory($query, string $category)
    {
        return $query->where('category', $category);
    }
    
    public function scopeOrdered($query)
    {
        return $query->orderBy('order')->orderBy('name');
    }
}
```

#### Livewire Components
```php
// app/Livewire/Onboarding/PersonaSelector.php
class PersonaSelector extends Component
{
    public ?string $selectedPersona = null;
    
    public function mount()
    {
        if (auth()->user()->persona) {
            $this->redirect('/dashboard');
        }
    }
    
    public function selectPersona(string $persona)
    {
        $this->selectedPersona = $persona;
    }
    
    public function savePersona()
    {
        $this->validate([
            'selectedPersona' => 'required|in:methodical_hobbyist,scaling_entrepreneur,natural_purist,perfectionist,family_crafter'
        ]);
        
        auth()->user()->update([
            'persona' => $this->selectedPersona,
            'onboarding_completed' => true,
            'onboarding_completed_at' => now(),
        ]);
        
        $dashboardRoute = match($this->selectedPersona) {
            'methodical_hobbyist' => '/dashboard/hobbyist',
            'scaling_entrepreneur' => '/dashboard/entrepreneur',
            'natural_purist' => '/dashboard/naturalist',
            'perfectionist' => '/dashboard/perfectionist',
            'family_crafter' => '/dashboard/family',
            default => '/dashboard'
        };
        
        return $this->redirect($dashboardRoute);
    }
    
    public function render()
    {
        return view('livewire.onboarding.persona-selector');
    }
}

// app/Livewire/Profile/InterestSelector.php
class InterestSelector extends Component
{
    public $selectedInterests = [];
    public $availableInterests;
    
    public function mount()
    {
        $this->selectedInterests = auth()->user()
            ->craftInterests()
            ->pluck('craft_interests.id')
            ->toArray();
            
        $this->availableInterests = CraftInterest::ordered()->get();
    }
    
    public function toggleInterest($interestId)
    {
        if (in_array($interestId, $this->selectedInterests)) {
            $this->selectedInterests = array_diff($this->selectedInterests, [$interestId]);
        } else {
            $this->selectedInterests[] = $interestId;
        }
    }
    
    public function save()
    {
        auth()->user()->craftInterests()->sync($this->selectedInterests);
        
        $this->dispatch('interests-updated');
        $this->dispatch('notify', [
            'type' => 'success',
            'message' => 'Your interests have been updated!'
        ]);
    }
    
    public function render()
    {
        return view('livewire.profile.interest-selector');
    }
}
```

### Definition of Done Checklist
- [ ] All acceptance tests written and passing
- [ ] Unit tests for business logic complete
- [ ] Code coverage > 90% for new code
- [ ] Pest tests follow project patterns
- [ ] Laravel Pint formatting applied
- [ ] Database migrations are reversible
- [ ] Seeders created for test data
- [ ] Factories defined for models
- [ ] UI components use Flux UI Pro
- [ ] Mobile responsive design verified
- [ ] Accessibility standards met (WCAG 2.1 AA)
- [ ] Security review completed
- [ ] Performance benchmarks met
- [ ] Documentation updated
- [ ] Code reviewed by senior developer

---

## SPRINT 2: User Dashboard & Navigation (Week 3-4)

### Sprint Goal
Create personalized dashboards and navigation based on user personas, providing quick access to relevant features.

### User Stories & Test Requirements

#### Story 2.1: Personalized Dashboard
**As a** logged-in user  
**I want to** see a dashboard customized for my persona  
**So that** I can quickly access relevant features

**Acceptance Tests Required:**
```php
// tests/Feature/Dashboard/PersonalizedDashboardTest.php

test('shows hobby-focused widgets for Margaret persona', function () {
    $user = User::factory()->create(['persona' => 'methodical_hobbyist']);
    
    $response = $this->actingAs($user)->get('/dashboard');
    
    $response->assertSee('Recent Recipes');
    $response->assertSee('Batch Journal');
    $response->assertSee('Photo Gallery');
    $response->assertSee('Recipe Collections');
    $response->assertDontSee('Sales Analytics');
    $response->assertDontSee('Inventory Alerts');
});

test('shows business metrics for Jason persona', function () {
    $user = User::factory()->create(['persona' => 'scaling_entrepreneur']);
    
    $response = $this->actingAs($user)->get('/dashboard');
    
    $response->assertSee('Sales Overview');
    $response->assertSee('Inventory Status');
    $response->assertSee('Cost Analysis');
    $response->assertSee('Production Schedule');
    $response->assertSee('Profit Margins');
});

test('shows natural ingredient tips for Sofia persona', function () {
    $user = User::factory()->create(['persona' => 'natural_purist']);
    
    $response = $this->actingAs($user)->get('/dashboard');
    
    $response->assertSee('Organic Ingredients');
    $response->assertSee('Sustainability Score');
    $response->assertSee('Natural Alternatives');
    $response->assertSee('Eco-Friendly Tips');
});

test('shows precision tools for David persona', function () {
    $user = User::factory()->create(['persona' => 'perfectionist']);
    
    $response = $this->actingAs($user)->get('/dashboard');
    
    $response->assertSee('Formula Analyzer');
    $response->assertSee('Precision Calculator');
    $response->assertSee('Variation Testing');
    $response->assertSee('Quality Metrics');
});

test('shows family-friendly content for Jennifer persona', function () {
    $user = User::factory()->create(['persona' => 'family_crafter']);
    
    $response = $this->actingAs($user)->get('/dashboard');
    
    $response->assertSee('Kid-Safe Recipes');
    $response->assertSee('Quick Projects');
    $response->assertSee('Family Activities');
    $response->assertSee('Safety Reminders');
});

test('displays recent recipes and activities', function () {
    $user = User::factory()->create();
    $recipes = Recipe::factory()->count(5)->create(['user_id' => $user->id]);
    
    Livewire::actingAs($user)
        ->test(Dashboard\RecentActivity::class)
        ->assertSee($recipes->first()->name)
        ->assertSee('Created ' . $recipes->first()->created_at->diffForHumans());
});

test('shows calculator quick access based on interests', function () {
    $user = User::factory()->create();
    $user->craftInterests()->attach(
        CraftInterest::where('slug', 'soap-making')->first()
    );
    
    $response = $this->actingAs($user)->get('/dashboard');
    
    $response->assertSee('Quick Soap Calculator');
    $response->assertSee('Launch Calculator');
});
```

#### Story 2.2: Responsive Navigation
**As a** user on any device  
**I want to** easily navigate the platform  
**So that** I can access features efficiently

**Acceptance Tests Required:**
```php
// tests/Feature/Navigation/ResponsiveNavigationTest.php

test('shows desktop sidebar on large screens', function () {
    $user = User::factory()->create();
    
    $response = $this->actingAs($user)
        ->get('/dashboard')
        ->assertSee('class="hidden lg:flex"', false)
        ->assertSee('data-sidebar="desktop"', false);
});

test('shows mobile hamburger menu on small screens', function () {
    $user = User::factory()->create();
    
    $response = $this->actingAs($user)
        ->withHeaders(['User-Agent' => 'Mobile'])
        ->get('/dashboard')
        ->assertSee('data-mobile-menu="toggle"', false)
        ->assertSee('class="lg:hidden"', false);
});

test('highlights current active section', function () {
    $user = User::factory()->create();
    
    Livewire::actingAs($user)
        ->test(Navigation\Sidebar::class)
        ->call('navigateTo', '/calculators/soap')
        ->assertSet('activeSection', 'calculators')
        ->assertSee('aria-current="page"', false);
});

test('collapses and expands sidebar sections', function () {
    $user = User::factory()->create();
    
    Livewire::actingAs($user)
        ->test(Navigation\Sidebar::class)
        ->assertSet('sectionsExpanded.calculators', true)
        ->call('toggleSection', 'calculators')
        ->assertSet('sectionsExpanded.calculators', false)
        ->call('toggleSection', 'calculators')
        ->assertSet('sectionsExpanded.calculators', true);
});

test('remembers sidebar state preference', function () {
    $user = User::factory()->create();
    
    Livewire::actingAs($user)
        ->test(Navigation\Sidebar::class)
        ->call('toggleSidebar')
        ->assertSet('isCollapsed', true);
    
    // Verify preference is saved
    $this->assertDatabaseHas('user_preferences', [
        'user_id' => $user->id,
        'key' => 'sidebar_collapsed',
        'value' => 'true'
    ]);
    
    // Verify preference is loaded on next visit
    Livewire::actingAs($user)
        ->test(Navigation\Sidebar::class)
        ->assertSet('isCollapsed', true);
});

test('shows persona-specific menu items', function () {
    $entrepreneur = User::factory()->create(['persona' => 'scaling_entrepreneur']);
    
    Livewire::actingAs($entrepreneur)
        ->test(Navigation\Sidebar::class)
        ->assertSee('Sales Reports')
        ->assertSee('Inventory')
        ->assertSee('Customers');
    
    $hobbyist = User::factory()->create(['persona' => 'methodical_hobbyist']);
    
    Livewire::actingAs($hobbyist)
        ->test(Navigation\Sidebar::class)
        ->assertDontSee('Sales Reports')
        ->assertSee('My Collections')
        ->assertSee('Photo Albums');
});
```

### Technical Requirements

#### Livewire Components
```php
// app/Livewire/Dashboard/PersonaDashboard.php
abstract class PersonaDashboard extends Component
{
    public User $user;
    public array $widgets = [];
    
    public function mount()
    {
        $this->user = auth()->user();
        $this->loadWidgets();
    }
    
    abstract protected function loadWidgets(): void;
    
    public function render()
    {
        return view('livewire.dashboard.persona-dashboard');
    }
}

// app/Livewire/Dashboard/HobbyistDashboard.php
class HobbyistDashboard extends PersonaDashboard
{
    protected function loadWidgets(): void
    {
        $this->widgets = [
            'recent_recipes' => [
                'component' => 'dashboard.widgets.recent-recipes',
                'title' => 'Recent Recipes',
                'span' => 'col-span-2',
            ],
            'batch_journal' => [
                'component' => 'dashboard.widgets.batch-journal',
                'title' => 'Batch Journal',
                'span' => 'col-span-1',
            ],
            'photo_gallery' => [
                'component' => 'dashboard.widgets.photo-gallery',
                'title' => 'Latest Photos',
                'span' => 'col-span-1',
            ],
            'recipe_collections' => [
                'component' => 'dashboard.widgets.recipe-collections',
                'title' => 'My Collections',
                'span' => 'col-span-2',
            ],
        ];
    }
}

// app/Livewire/Dashboard/EntrepreneurDashboard.php
class EntrepreneurDashboard extends PersonaDashboard
{
    protected function loadWidgets(): void
    {
        $this->widgets = [
            'sales_overview' => [
                'component' => 'dashboard.widgets.sales-overview',
                'title' => 'Sales Overview',
                'span' => 'col-span-2',
            ],
            'inventory_status' => [
                'component' => 'dashboard.widgets.inventory-status',
                'title' => 'Inventory Alerts',
                'span' => 'col-span-1',
            ],
            'cost_analysis' => [
                'component' => 'dashboard.widgets.cost-analysis',
                'title' => 'Cost Analysis',
                'span' => 'col-span-1',
            ],
            'production_schedule' => [
                'component' => 'dashboard.widgets.production-schedule',
                'title' => 'Production Schedule',
                'span' => 'col-span-2',
            ],
        ];
    }
}
```

---

## SPRINT 3: Soap Calculator Core (Week 5-6)

### Sprint Goal
Implement a comprehensive soap calculator with lye calculations, safety validations, and property predictions.

### User Stories & Test Requirements

#### Story 3.1: Soap Recipe Calculator
**As a** soap maker  
**I want to** calculate precise lye amounts for my oil combination  
**So that** I can create safe, balanced soap recipes

**Acceptance Tests Required:**
```php
// tests/Feature/Calculators/SoapCalculatorTest.php

test('calculates NaOH amount for given oils', function () {
    $user = User::factory()->create();
    
    Livewire::actingAs($user)
        ->test(Calculators\Soap\SoapCalculator::class)
        ->set('oils', [
            ['name' => 'Coconut Oil', 'weight' => 300, 'unit' => 'g'],
            ['name' => 'Olive Oil', 'weight' => 400, 'unit' => 'g'],
            ['name' => 'Palm Oil', 'weight' => 300, 'unit' => 'g'],
        ])
        ->set('superfat', 5)
        ->set('lyeType', 'NaOH')
        ->call('calculate')
        ->assertSet('results.lye_amount', 138.15) // Calculated value
        ->assertSet('results.lye_unit', 'g')
        ->assertHasNoErrors();
});

test('calculates KOH amount for liquid soap', function () {
    $user = User::factory()->create();
    
    Livewire::actingAs($user)
        ->test(Calculators\Soap\SoapCalculator::class)
        ->set('oils', [
            ['name' => 'Coconut Oil', 'weight' => 500, 'unit' => 'g'],
            ['name' => 'Castor Oil', 'weight' => 100, 'unit' => 'g'],
        ])
        ->set('superfat', 3)
        ->set('lyeType', 'KOH')
        ->call('calculate')
        ->assertSet('results.lye_amount', 193.89) // Calculated value
        ->assertSet('results.lye_unit', 'g');
});

test('enforces minimum 5% superfat for safety', function () {
    $user = User::factory()->create();
    
    Livewire::actingAs($user)
        ->test(Calculators\Soap\SoapCalculator::class)
        ->set('oils', [
            ['name' => 'Coconut Oil', 'weight' => 500, 'unit' => 'g'],
        ])
        ->set('superfat', 2)
        ->call('calculate')
        ->assertHasErrors(['superfat' => 'min'])
        ->assertSee('Superfat must be at least 5% for safety');
});

test('validates total oil weight is positive', function () {
    $user = User::factory()->create();
    
    Livewire::actingAs($user)
        ->test(Calculators\Soap\SoapCalculator::class)
        ->set('oils', [])
        ->call('calculate')
        ->assertHasErrors(['oils' => 'required'])
        ->assertSee('Please add at least one oil');
});

test('converts between weight units', function () {
    $user = User::factory()->create();
    
    Livewire::actingAs($user)
        ->test(Calculators\Soap\SoapCalculator::class)
        ->set('oils', [
            ['name' => 'Coconut Oil', 'weight' => 10, 'unit' => 'oz'],
        ])
        ->set('outputUnit', 'g')
        ->call('calculate')
        ->assertSet('results.total_oil_weight', 283.5) // 10 oz in grams
        ->assertSet('results.weight_unit', 'g');
});

test('calculates water amount based on concentration', function () {
    $user = User::factory()->create();
    
    Livewire::actingAs($user)
        ->test(Calculators\Soap\SoapCalculator::class)
        ->set('oils', [
            ['name' => 'Olive Oil', 'weight' => 1000, 'unit' => 'g'],
        ])
        ->set('lyeConcentration', 33) // 33% lye concentration
        ->call('calculate')
        ->assertSet('results.water_amount', 277.27) // Calculated water amount
        ->assertSet('results.water_unit', 'g');
});

test('shows warnings for high cleansing values', function () {
    $user = User::factory()->create();
    
    Livewire::actingAs($user)
        ->test(Calculators\Soap\SoapCalculator::class)
        ->set('oils', [
            ['name' => 'Coconut Oil', 'weight' => 800, 'unit' => 'g'],
            ['name' => 'Palm Kernel Oil', 'weight' => 200, 'unit' => 'g'],
        ])
        ->call('calculate')
        ->assertSee('Warning: High cleansing value may be drying to skin')
        ->assertSet('results.warnings', function ($warnings) {
            return in_array('high_cleansing', $warnings);
        });
});

test('prevents negative superfat values', function () {
    $user = User::factory()->create();
    
    Livewire::actingAs($user)
        ->test(Calculators\Soap\SoapCalculator::class)
        ->set('superfat', -5)
        ->call('calculate')
        ->assertHasErrors(['superfat' => 'min']);
});
```

**Unit Tests Required:**
```php
// tests/Unit/Calculators/SoapCalculatorEngineTest.php

test('uses correct SAP values for each oil', function () {
    $calculator = new SoapCalculatorEngine();
    
    expect($calculator->getSapValue('Coconut Oil', 'NaOH'))->toBe(0.183);
    expect($calculator->getSapValue('Olive Oil', 'NaOH'))->toBe(0.135);
    expect($calculator->getSapValue('Palm Oil', 'NaOH'))->toBe(0.142);
    expect($calculator->getSapValue('Coconut Oil', 'KOH'))->toBe(0.257);
});

test('calculates soap properties accurately', function () {
    $calculator = new SoapCalculatorEngine();
    
    $oils = [
        ['name' => 'Coconut Oil', 'weight' => 30], // 30%
        ['name' => 'Olive Oil', 'weight' => 40],   // 40%
        ['name' => 'Palm Oil', 'weight' => 30],    // 30%
    ];
    
    $properties = $calculator->calculateProperties($oils);
    
    expect($properties['hardness'])->toBe(47);
    expect($properties['cleansing'])->toBe(21);
    expect($properties['conditioning'])->toBe(49);
    expect($properties['bubbly'])->toBe(21);
    expect($properties['creamy'])->toBe(26);
});

test('handles decimal precision correctly', function () {
    $calculator = new SoapCalculatorEngine();
    
    $lyeAmount = $calculator->calculateLye(
        oils: [['name' => 'Olive Oil', 'weight' => 453.592]], // 1 lb in grams
        lyeType: 'NaOH',
        superfat: 5
    );
    
    expect($lyeAmount)->toBe(58.11); // Rounded to 2 decimal places
});

test('validates oil percentages sum to 100', function () {
    $calculator = new SoapCalculatorEngine();
    
    $oils = [
        ['name' => 'Coconut Oil', 'percentage' => 30],
        ['name' => 'Olive Oil', 'percentage' => 40],
        ['name' => 'Palm Oil', 'percentage' => 29], // Sum = 99%
    ];
    
    expect($calculator->validatePercentages($oils))->toBeFalse();
    
    $oils[2]['percentage'] = 30; // Sum = 100%
    
    expect($calculator->validatePercentages($oils))->toBeTrue();
});

test('calculates INS value correctly', function () {
    $calculator = new SoapCalculatorEngine();
    
    $oils = [
        ['name' => 'Coconut Oil', 'weight' => 25],
        ['name' => 'Olive Oil', 'weight' => 50],
        ['name' => 'Castor Oil', 'weight' => 25],
    ];
    
    $ins = $calculator->calculateINS($oils);
    
    expect($ins)->toBe(136); // Expected INS value
});

test('predicts hardness within range', function () {
    $calculator = new SoapCalculatorEngine();
    
    $hardness = $calculator->calculateHardness([
        ['name' => 'Coconut Oil', 'weight' => 100],
    ]);
    
    expect($hardness)->toBeGreaterThanOrEqual(0);
    expect($hardness)->toBeLessThanOrEqual(100);
});

test('calculates iodine value', function () {
    $calculator = new SoapCalculatorEngine();
    
    $iodine = $calculator->calculateIodineValue([
        ['name' => 'Olive Oil', 'weight' => 100],
    ]);
    
    expect($iodine)->toBe(85); // Olive oil iodine value
});
```

#### Story 3.2: Oil Database & Properties
**As a** soap maker  
**I want to** select oils from a comprehensive database  
**So that** I can see their properties and effects on my soap

**Acceptance Tests Required:**
```php
// tests/Feature/Ingredients/OilDatabaseTest.php

test('displays searchable oil list', function () {
    $user = User::factory()->create();
    
    Livewire::actingAs($user)
        ->test(Ingredients\OilSelector::class)
        ->set('search', 'coconut')
        ->assertSee('Coconut Oil')
        ->assertSee('Coconut Oil (76 degree)')
        ->assertSee('Fractionated Coconut Oil')
        ->assertDontSee('Olive Oil');
});

test('shows SAP values for each oil', function () {
    $user = User::factory()->create();
    
    Livewire::actingAs($user)
        ->test(Ingredients\OilDetails::class)
        ->call('selectOil', 'coconut-oil')
        ->assertSee('SAP Value (NaOH): 0.183')
        ->assertSee('SAP Value (KOH): 0.257');
});

test('displays fatty acid profiles', function () {
    $user = User::factory()->create();
    
    Livewire::actingAs($user)
        ->test(Ingredients\OilDetails::class)
        ->call('selectOil', 'olive-oil')
        ->assertSee('Oleic Acid: 72%')
        ->assertSee('Linoleic Acid: 10%')
        ->assertSee('Palmitic Acid: 13%');
});

test('filters oils by properties', function () {
    $user = User::factory()->create();
    
    Livewire::actingAs($user)
        ->test(Ingredients\OilSelector::class)
        ->set('filters.high_cleansing', true)
        ->assertSee('Coconut Oil')
        ->assertSee('Palm Kernel Oil')
        ->assertSee('Babassu Oil')
        ->assertDontSee('Olive Oil')
        ->assertDontSee('Avocado Oil');
});

test('allows custom oil addition', function () {
    $user = User::factory()->create();
    
    Livewire::actingAs($user)
        ->test(Ingredients\CustomOilForm::class)
        ->set('name', 'Mystery Oil')
        ->set('sapNaoh', 0.150)
        ->set('sapKoh', 0.210)
        ->call('save')
        ->assertHasNoErrors();
    
    $this->assertDatabaseHas('custom_oils', [
        'user_id' => $user->id,
        'name' => 'Mystery Oil',
        'sap_naoh' => 0.150,
    ]);
});

test('shows oil substitution suggestions', function () {
    $user = User::factory()->create();
    
    Livewire::actingAs($user)
        ->test(Ingredients\OilSubstitutions::class)
        ->call('findSubstitutes', 'palm-oil')
        ->assertSee('Suggested Substitutions:')
        ->assertSee('Lard (similar hardness)')
        ->assertSee('Tallow (similar properties)')
        ->assertSee('Cocoa Butter (vegan alternative)');
});
```

**Test Data Fixtures:**
```php
// database/seeders/OilsSeeder.php
class OilsSeeder extends Seeder
{
    public function run(): void
    {
        $oils = [
            [
                'name' => 'Coconut Oil',
                'slug' => 'coconut-oil',
                'sap_naoh' => 0.183,
                'sap_koh' => 0.257,
                'iodine' => 10,
                'ins' => 258,
                'lauric' => 48,
                'myristic' => 19,
                'palmitic' => 9,
                'stearic' => 3,
                'oleic' => 8,
                'linoleic' => 2,
                'linolenic' => 0,
                'hardness' => 79,
                'cleansing' => 67,
                'conditioning' => 10,
                'bubbly' => 67,
                'creamy' => 12,
            ],
            [
                'name' => 'Olive Oil',
                'slug' => 'olive-oil',
                'sap_naoh' => 0.135,
                'sap_koh' => 0.190,
                'iodine' => 85,
                'ins' => 105,
                'lauric' => 0,
                'myristic' => 0,
                'palmitic' => 13,
                'stearic' => 3,
                'oleic' => 72,
                'linoleic' => 10,
                'linolenic' => 1,
                'hardness' => 16,
                'cleansing' => 0,
                'conditioning' => 82,
                'bubbly' => 0,
                'creamy' => 16,
            ],
            // ... Add all 50+ common oils with their properties
        ];
        
        foreach ($oils as $oil) {
            DB::table('oils')->insert(array_merge($oil, [
                'created_at' => now(),
                'updated_at' => now(),
            ]));
        }
    }
}
```

#### Story 3.3: Safety Validations
**As a** platform provider  
**I want to** enforce safety rules in soap calculations  
**So that** users create safe recipes and avoid injuries

**Acceptance Tests Required:**
```php
// tests/Feature/Safety/SoapSafetyValidationTest.php

test('blocks recipes with superfat below 5%', function () {
    $user = User::factory()->create();
    
    Livewire::actingAs($user)
        ->test(Calculators\Soap\SoapCalculator::class)
        ->set('superfat', 3)
        ->call('calculate')
        ->assertHasErrors(['superfat'])
        ->assertSee('Minimum 5% superfat required for safety');
});

test('warns about high lye concentration', function () {
    $user = User::factory()->create();
    
    Livewire::actingAs($user)
        ->test(Calculators\Soap\SoapCalculator::class)
        ->set('lyeConcentration', 50) // 50% is very high
        ->call('calculate')
        ->assertSee('Warning: High lye concentration')
        ->assertSee('Recommended range: 25-40%');
});

test('alerts for high coconut oil percentage', function () {
    $user = User::factory()->create();
    
    Livewire::actingAs($user)
        ->test(Calculators\Soap\SoapCalculator::class)
        ->set('oils', [
            ['name' => 'Coconut Oil', 'weight' => 100, 'unit' => '%'],
        ])
        ->call('calculate')
        ->assertSee('Warning: 100% coconut oil will be very drying')
        ->assertSee('Consider adding moisturizing oils');
});

test('requires safety disclaimer acceptance', function () {
    $user = User::factory()->create(['accepted_safety_terms' => false]);
    
    Livewire::actingAs($user)
        ->test(Calculators\Soap\SoapCalculator::class)
        ->assertSee('Safety Disclaimer')
        ->assertSee('I understand the risks')
        ->set('acceptedSafety', false)
        ->call('calculate')
        ->assertHasErrors(['acceptedSafety']);
});

test('validates fragrance load limits', function () {
    $user = User::factory()->create();
    
    Livewire::actingAs($user)
        ->test(Calculators\Soap\SoapCalculator::class)
        ->set('fragrancePercentage', 10) // Too high
        ->call('calculate')
        ->assertSee('Warning: Fragrance load exceeds safe limit')
        ->assertSee('Maximum recommended: 6%');
});

test('checks for allergen ingredients', function () {
    $user = User::factory()->create();
    
    Livewire::actingAs($user)
        ->test(Calculators\Soap\SoapCalculator::class)
        ->set('oils', [
            ['name' => 'Almond Oil', 'weight' => 100],
        ])
        ->call('calculate')
        ->assertSee('Allergen Warning')
        ->assertSee('Contains tree nut oils');
});
```

### Technical Requirements

#### Database Schema
```php
// database/migrations/2024_01_15_000001_create_oils_table.php
Schema::create('oils', function (Blueprint $table) {
    $table->id();
    $table->string('name');
    $table->string('slug')->unique();
    $table->decimal('sap_naoh', 5, 3);
    $table->decimal('sap_koh', 5, 3);
    $table->integer('iodine')->nullable();
    $table->integer('ins')->nullable();
    
    // Fatty acid profile (percentages)
    $table->integer('lauric')->default(0);
    $table->integer('myristic')->default(0);
    $table->integer('palmitic')->default(0);
    $table->integer('stearic')->default(0);
    $table->integer('ricinoleic')->default(0);
    $table->integer('oleic')->default(0);
    $table->integer('linoleic')->default(0);
    $table->integer('linolenic')->default(0);
    
    // Soap properties
    $table->integer('hardness')->default(0);
    $table->integer('cleansing')->default(0);
    $table->integer('conditioning')->default(0);
    $table->integer('bubbly')->default(0);
    $table->integer('creamy')->default(0);
    
    $table->text('description')->nullable();
    $table->json('allergens')->nullable();
    $table->boolean('is_common')->default(true);
    $table->integer('sort_order')->default(0);
    
    $table->timestamps();
    
    $table->index('slug');
    $table->index('is_common');
});

// database/migrations/2024_01_15_000002_create_custom_oils_table.php
Schema::create('custom_oils', function (Blueprint $table) {
    $table->id();
    $table->foreignId('user_id')->constrained()->cascadeOnDelete();
    $table->string('name');
    $table->decimal('sap_naoh', 5, 3);
    $table->decimal('sap_koh', 5, 3);
    $table->json('properties')->nullable();
    $table->timestamps();
    
    $table->index(['user_id', 'name']);
});

// database/migrations/2024_01_15_000003_create_soap_recipes_table.php
Schema::create('soap_recipes', function (Blueprint $table) {
    $table->id();
    $table->foreignId('user_id')->constrained()->cascadeOnDelete();
    $table->string('name');
    $table->text('description')->nullable();
    $table->enum('lye_type', ['NaOH', 'KOH', 'Both']);
    $table->decimal('superfat', 4, 2);
    $table->decimal('lye_concentration', 4, 2)->nullable();
    $table->decimal('water_lye_ratio', 4, 2)->nullable();
    $table->json('oils'); // Array of oils with amounts
    $table->json('additives')->nullable();
    $table->json('properties'); // Calculated properties
    $table->json('results'); // Calculation results
    $table->boolean('is_public')->default(false);
    $table->integer('views_count')->default(0);
    $table->integer('favorites_count')->default(0);
    $table->timestamps();
    
    $table->index(['user_id', 'created_at']);
    $table->index('is_public');
});
```

#### Service Classes
```php
// app/Services/Calculators/SoapCalculatorEngine.php
class SoapCalculatorEngine
{
    private array $sapValues;
    private array $oilProperties;
    
    public function __construct()
    {
        $this->loadOilDatabase();
    }
    
    public function calculateLye(
        array $oils,
        string $lyeType,
        float $superfat
    ): float {
        $totalLye = 0;
        
        foreach ($oils as $oil) {
            $oilWeight = $this->convertToGrams($oil['weight'], $oil['unit']);
            $sapValue = $this->getSapValue($oil['name'], $lyeType);
            $totalLye += $oilWeight * $sapValue;
        }
        
        // Apply superfat discount
        $totalLye = $totalLye * (1 - $superfat / 100);
        
        return round($totalLye, 2);
    }
    
    public function calculateWater(
        float $lyeAmount,
        float $concentration
    ): float {
        // Water = (lye / concentration) - lye
        $totalSolution = $lyeAmount / ($concentration / 100);
        $water = $totalSolution - $lyeAmount;
        
        return round($water, 2);
    }
    
    public function calculateProperties(array $oils): array
    {
        $properties = [
            'hardness' => 0,
            'cleansing' => 0,
            'conditioning' => 0,
            'bubbly' => 0,
            'creamy' => 0,
            'iodine' => 0,
            'ins' => 0,
        ];
        
        $totalWeight = array_sum(array_column($oils, 'weight'));
        
        foreach ($oils as $oil) {
            $percentage = ($oil['weight'] / $totalWeight) * 100;
            $oilData = $this->getOilProperties($oil['name']);
            
            foreach ($properties as $key => &$value) {
                $value += ($oilData[$key] ?? 0) * $percentage / 100;
            }
        }
        
        return array_map(fn($v) => round($v), $properties);
    }
    
    public function validateSafety(array $data): array
    {
        $warnings = [];
        
        if ($data['superfat'] < 5) {
            $warnings[] = [
                'type' => 'danger',
                'message' => 'Superfat below 5% may result in harsh soap',
            ];
        }
        
        if (($data['lye_concentration'] ?? 33) > 40) {
            $warnings[] = [
                'type' => 'warning',
                'message' => 'High lye concentration - handle with extra care',
            ];
        }
        
        $properties = $this->calculateProperties($data['oils']);
        
        if ($properties['cleansing'] > 20) {
            $warnings[] = [
                'type' => 'info',
                'message' => 'High cleansing value may be drying to skin',
            ];
        }
        
        if ($properties['iodine'] > 70) {
            $warnings[] = [
                'type' => 'info',
                'message' => 'High iodine value - soap may become rancid faster',
            ];
        }
        
        return $warnings;
    }
    
    public function getSapValue(string $oilName, string $lyeType): float
    {
        $oil = Oil::where('name', $oilName)->first();
        
        if (!$oil) {
            throw new \Exception("Unknown oil: {$oilName}");
        }
        
        return $lyeType === 'NaOH' ? $oil->sap_naoh : $oil->sap_koh;
    }
    
    private function convertToGrams(float $weight, string $unit): float
    {
        return match($unit) {
            'g' => $weight,
            'kg' => $weight * 1000,
            'oz' => $weight * 28.35,
            'lb' => $weight * 453.592,
            default => $weight,
        };
    }
}

// app/Services/Ingredients/OilService.php
class OilService
{
    public function searchOils(string $query, array $filters = []): Collection
    {
        $oils = Oil::query();
        
        if ($query) {
            $oils->where('name', 'like', "%{$query}%");
        }
        
        if ($filters['high_cleansing'] ?? false) {
            $oils->where('cleansing', '>', 30);
        }
        
        if ($filters['moisturizing'] ?? false) {
            $oils->where('conditioning', '>', 60);
        }
        
        if ($filters['hard_bar'] ?? false) {
            $oils->where('hardness', '>', 40);
        }
        
        return $oils->orderBy('sort_order')->orderBy('name')->get();
    }
    
    public function getOilProperties(string $oilName): array
    {
        $oil = Oil::where('name', $oilName)->firstOrFail();
        
        return [
            'hardness' => $oil->hardness,
            'cleansing' => $oil->cleansing,
            'conditioning' => $oil->conditioning,
            'bubbly' => $oil->bubbly,
            'creamy' => $oil->creamy,
            'iodine' => $oil->iodine,
            'ins' => $oil->ins,
        ];
    }
    
    public function suggestSubstitutions(string $oilName): Collection
    {
        $oil = Oil::where('name', $oilName)->firstOrFail();
        
        // Find oils with similar properties
        return Oil::where('id', '!=', $oil->id)
            ->whereBetween('hardness', [$oil->hardness - 10, $oil->hardness + 10])
            ->whereBetween('conditioning', [$oil->conditioning - 10, $oil->conditioning + 10])
            ->orderByRaw('ABS(ins - ?)', [$oil->ins])
            ->limit(5)
            ->get();
    }
}
```

#### Livewire Components
```php
// app/Livewire/Calculators/Soap/SoapCalculator.php
class SoapCalculator extends Component
{
    public array $oils = [];
    public float $superfat = 5;
    public string $lyeType = 'NaOH';
    public float $lyeConcentration = 33;
    public ?array $results = null;
    public array $warnings = [];
    public bool $acceptedSafety = false;
    
    protected $rules = [
        'oils' => 'required|array|min:1',
        'oils.*.name' => 'required|string',
        'oils.*.weight' => 'required|numeric|min:0.01',
        'oils.*.unit' => 'required|in:g,kg,oz,lb,%',
        'superfat' => 'required|numeric|min:5|max:20',
        'lyeType' => 'required|in:NaOH,KOH',
        'lyeConcentration' => 'required|numeric|min:25|max:50',
        'acceptedSafety' => 'accepted',
    ];
    
    public function mount()
    {
        $this->acceptedSafety = auth()->user()->accepted_safety_terms ?? false;
    }
    
    public function addOil()
    {
        $this->oils[] = [
            'name' => '',
            'weight' => 0,
            'unit' => 'g',
        ];
    }
    
    public function removeOil($index)
    {
        unset($this->oils[$index]);
        $this->oils = array_values($this->oils);
    }
    
    public function calculate()
    {
        $this->validate();
        
        $calculator = new SoapCalculatorEngine();
        
        // Calculate lye amount
        $lyeAmount = $calculator->calculateLye(
            $this->oils,
            $this->lyeType,
            $this->superfat
        );
        
        // Calculate water amount
        $waterAmount = $calculator->calculateWater(
            $lyeAmount,
            $this->lyeConcentration
        );
        
        // Calculate properties
        $properties = $calculator->calculateProperties($this->oils);
        
        // Check safety
        $this->warnings = $calculator->validateSafety([
            'oils' => $this->oils,
            'superfat' => $this->superfat,
            'lye_concentration' => $this->lyeConcentration,
        ]);
        
        $this->results = [
            'lye_amount' => $lyeAmount,
            'lye_unit' => 'g',
            'water_amount' => $waterAmount,
            'water_unit' => 'g',
            'total_batch_weight' => array_sum(array_column($this->oils, 'weight')) + $lyeAmount + $waterAmount,
            'properties' => $properties,
            'warnings' => $this->warnings,
        ];
        
        // Save to user's history
        if (auth()->check()) {
            $this->saveToHistory();
        }
        
        $this->dispatch('calculation-complete', $this->results);
    }
    
    private function saveToHistory()
    {
        SoapRecipe::create([
            'user_id' => auth()->id(),
            'name' => 'Untitled Recipe ' . now()->format('Y-m-d H:i'),
            'lye_type' => $this->lyeType,
            'superfat' => $this->superfat,
            'lye_concentration' => $this->lyeConcentration,
            'oils' => $this->oils,
            'properties' => $this->results['properties'],
            'results' => $this->results,
        ]);
    }
    
    public function render()
    {
        return view('livewire.calculators.soap.soap-calculator');
    }
}
```

### Definition of Done Checklist
- [ ] All acceptance tests written and passing
- [ ] Unit tests achieve 100% coverage for calculator engine
- [ ] Safety validations implemented and tested
- [ ] Oil database seeded with 50+ oils
- [ ] Calculator UI responsive on mobile
- [ ] Results can be saved to user account
- [ ] Print-friendly output format available
- [ ] Performance: calculations complete in <100ms
- [ ] Accessibility: keyboard navigable, screen reader compatible
- [ ] Documentation: calculator help guide written
- [ ] Code review completed
- [ ] Security review passed (no formula manipulation)

---

## Database Migration Strategy

### Migration Order and Dependencies
1. **Phase 1: User System** (Sprint 1-2)
   - User enhancements (persona, experience level)
   - Social logins
   - User preferences
   - Craft interests

2. **Phase 2: Ingredients** (Sprint 3-6)
   - Oils database
   - Waxes database
   - Additives database
   - Custom ingredients

3. **Phase 3: Recipes** (Sprint 7-8)
   - Recipe tables (soap, candle, lotion)
   - Recipe versions
   - Recipe sharing
   - Recipe categories and tags

4. **Phase 4: Business Features** (Sprint 9-10)
   - Batch production
   - Inventory
   - Costs and pricing
   - Labels

5. **Phase 5: Analytics** (Sprint 11-12)
   - Event tracking
   - User analytics
   - Calculator usage
   - Performance metrics

### Migration Testing Requirements
```php
// tests/Feature/Database/MigrationTest.php

test('all migrations are reversible', function () {
    $this->artisan('migrate:fresh');
    $this->artisan('migrate:rollback', ['--step' => 999]);
    
    $this->assertDatabaseCount('migrations', 0);
});

test('seeders create required data', function () {
    $this->artisan('migrate:fresh', ['--seed' => true]);
    
    $this->assertDatabaseCount('oils', 50);
    $this->assertDatabaseCount('craft_interests', 15);
    $this->assertDatabaseCount('personas', 5);
});

test('factories generate valid data', function () {
    User::factory()->count(10)->create();
    Recipe::factory()->count(20)->create();
    
    $this->assertDatabaseCount('users', 10);
    $this->assertDatabaseCount('recipes', 20);
});
```

---

## API Design Standards

### RESTful API Endpoints

#### Calculator APIs
```
POST   /api/v1/calculators/soap/calculate
POST   /api/v1/calculators/candle/calculate
POST   /api/v1/calculators/lotion/calculate
GET    /api/v1/calculators/soap/oils
GET    /api/v1/calculators/candle/waxes
```

#### Recipe APIs
```
GET    /api/v1/recipes
GET    /api/v1/recipes/{id}
POST   /api/v1/recipes
PUT    /api/v1/recipes/{id}
DELETE /api/v1/recipes/{id}
POST   /api/v1/recipes/{id}/duplicate
POST   /api/v1/recipes/{id}/share
GET    /api/v1/recipes/{id}/versions
POST   /api/v1/recipes/{id}/favorite
```

#### Ingredient APIs
```
GET    /api/v1/ingredients/search
GET    /api/v1/ingredients/oils
GET    /api/v1/ingredients/oils/{id}
POST   /api/v1/ingredients/custom-oils
GET    /api/v1/ingredients/{id}/substitutes
```

### API Testing Requirements
```php
// tests/Feature/Api/SoapCalculatorApiTest.php

test('calculator API validates input', function () {
    $response = $this->postJson('/api/v1/calculators/soap/calculate', [
        'oils' => [],
    ]);
    
    $response->assertStatus(422)
        ->assertJsonValidationErrors(['oils']);
});

test('calculator API returns correct structure', function () {
    $response = $this->postJson('/api/v1/calculators/soap/calculate', [
        'oils' => [
            ['name' => 'Coconut Oil', 'weight' => 500, 'unit' => 'g'],
        ],
        'superfat' => 5,
        'lyeType' => 'NaOH',
    ]);
    
    $response->assertStatus(200)
        ->assertJsonStructure([
            'data' => [
                'lye_amount',
                'water_amount',
                'properties' => [
                    'hardness',
                    'cleansing',
                    'conditioning',
                ],
            ],
        ]);
});

test('API enforces rate limiting', function () {
    for ($i = 0; $i < 60; $i++) {
        $this->postJson('/api/v1/calculators/soap/calculate', []);
    }
    
    $response = $this->postJson('/api/v1/calculators/soap/calculate', []);
    
    $response->assertStatus(429); // Too Many Requests
});
```

---

## Performance Requirements

### Page Load Time Targets
| Page Type | Target | Mobile 3G |
|-----------|--------|-----------|
| Homepage | < 1s | < 3s |
| Calculator Pages | < 2s | < 3s |
| Recipe List (100 items) | < 1.5s | < 3s |
| Dashboard | < 1.5s | < 3s |

### Calculator Performance Targets
| Operation | Target Time |
|-----------|------------|
| Calculation | < 100ms |
| Validation | < 50ms |
| Auto-save | 2s delay |
| Search | < 200ms |
| Oil Selection | < 100ms |

### Performance Testing
```php
// tests/Feature/Performance/CalculatorPerformanceTest.php

test('soap calculator completes within 100ms', function () {
    $start = microtime(true);
    
    $calculator = new SoapCalculatorEngine();
    $calculator->calculateLye(
        [['name' => 'Coconut Oil', 'weight' => 1000]],
        'NaOH',
        5
    );
    
    $duration = (microtime(true) - $start) * 1000;
    
    expect($duration)->toBeLessThan(100);
});

test('ingredient search returns within 200ms', function () {
    Oil::factory()->count(100)->create();
    
    $start = microtime(true);
    
    $service = new OilService();
    $service->searchOils('coconut');
    
    $duration = (microtime(true) - $start) * 1000;
    
    expect($duration)->toBeLessThan(200);
});

test('page loads within performance budget', function () {
    $user = User::factory()->create();
    
    $start = microtime(true);
    $response = $this->actingAs($user)->get('/calculators/soap');
    $duration = (microtime(true) - $start);
    
    expect($duration)->toBeLessThan(2.0);
    $response->assertStatus(200);
});
```

---

## Security Requirements

### Authentication & Authorization
- Multi-factor authentication (MFA) option
- Session timeout after 30 minutes of inactivity
- Rate limiting: 5 login attempts per minute
- Password requirements: 8+ characters, mixed case, number
- Account lockout after 10 failed attempts

### Data Protection
- All traffic over HTTPS
- Sensitive data encrypted at rest
- CSRF protection on all forms
- XSS prevention via content sanitization
- SQL injection prevention via parameterized queries

### Security Testing
```php
// tests/Feature/Security/AuthenticationSecurityTest.php

test('enforces rate limiting on login', function () {
    for ($i = 0; $i < 5; $i++) {
        $this->post('/login', [
            'email' => 'test@example.com',
            'password' => 'wrong',
        ]);
    }
    
    $response = $this->post('/login', [
        'email' => 'test@example.com',
        'password' => 'wrong',
    ]);
    
    $response->assertStatus(429);
});

test('prevents SQL injection in search', function () {
    $response = $this->get("/api/ingredients/search?q='; DROP TABLE users; --");
    
    $response->assertStatus(200);
    $this->assertDatabaseHas('users', ['id' => 1]);
});

test('sanitizes user HTML input', function () {
    $user = User::factory()->create();
    
    Livewire::actingAs($user)
        ->test(RecipeForm::class)
        ->set('name', '<script>alert("XSS")</script>Recipe')
        ->call('save');
    
    $this->assertDatabaseMissing('recipes', [
        'name' => '<script>alert("XSS")</script>Recipe',
    ]);
    
    $this->assertDatabaseHas('recipes', [
        'name' => 'Recipe',
    ]);
});

test('validates file upload types', function () {
    Storage::fake();
    
    $user = User::factory()->create();
    $file = UploadedFile::fake()->create('malicious.exe', 100);
    
    Livewire::actingAs($user)
        ->test(PhotoUpload::class)
        ->set('photo', $file)
        ->call('upload')
        ->assertHasErrors(['photo' => 'mimes']);
});

test('enforces CSRF tokens', function () {
    $user = User::factory()->create();
    
    $this->actingAs($user);
    
    // Attempt request without CSRF token
    $response = $this->withoutMiddleware(VerifyCsrfToken::class)
        ->post('/recipes', ['name' => 'Test Recipe']);
    
    $response->assertStatus(419); // CSRF token mismatch
});
```

---

## Accessibility Requirements

### WCAG 2.1 Level AA Compliance

#### Requirements
1. **Keyboard Navigation**
   - All interactive elements accessible via keyboard
   - Visible focus indicators
   - Logical tab order
   - Skip navigation links

2. **Screen Reader Support**
   - Semantic HTML structure
   - ARIA labels for complex widgets
   - Alt text for images
   - Form labels and descriptions

3. **Visual Design**
   - Color contrast ratio ≥ 4.5:1 for normal text
   - Color contrast ratio ≥ 3:1 for large text
   - No information conveyed by color alone
   - Responsive text sizing

### Accessibility Testing
```php
// tests/Feature/Accessibility/A11yTest.php

test('calculator is keyboard navigable', function () {
    $this->markTestIncomplete('Requires browser testing setup');
    
    // This would use Laravel Dusk or similar
    $this->browse(function ($browser) {
        $browser->visit('/calculators/soap')
            ->keys('', ['{tab}'])
            ->assertFocused('#oil-selector')
            ->keys('', ['{tab}'])
            ->assertFocused('#weight-input')
            ->keys('', ['{tab}'])
            ->assertFocused('#calculate-button');
    });
});

test('includes skip navigation links', function () {
    $response = $this->get('/');
    
    $response->assertSee('Skip to main content');
    $response->assertSee('Skip to navigation');
});

test('forms have proper labels', function () {
    $response = $this->get('/calculators/soap');
    
    $response->assertSee('<label for="oil-select"', false);
    $response->assertSee('<label for="weight-input"', false);
    $response->assertSee('<label for="superfat-input"', false);
});

test('images have alt text', function () {
    $response = $this->get('/');
    
    // Check that all images have alt attributes
    preg_match_all('/<img[^>]+>/', $response->content(), $images);
    
    foreach ($images[0] as $img) {
        expect($img)->toContain('alt=');
    }
});

test('meets color contrast requirements', function () {
    $this->markTestIncomplete('Requires automated accessibility testing tool');
    
    // This would use a tool like axe-core
    $this->checkAccessibility('/calculators/soap', [
        'color-contrast' => true,
    ]);
});
```

---

## Quality Assurance Process

### Code Review Checklist
- [ ] Tests written before implementation (TDD)
- [ ] All tests passing without modification
- [ ] Code coverage meets requirements (>90%)
- [ ] Laravel Pint formatting applied
- [ ] No commented-out code
- [ ] Database queries optimized (no N+1)
- [ ] Error handling comprehensive
- [ ] Logging added for debugging
- [ ] Documentation updated
- [ ] Security best practices followed

### Definition of Ready
- User story clearly defined with acceptance criteria
- Test cases documented
- UI/UX designs approved (if applicable)
- Technical approach reviewed
- Dependencies identified
- Estimated story points assigned

### Definition of Done
- Code implemented following TDD
- All tests passing
- Code review completed
- Coverage requirements met (>90%)
- Documentation complete
- Responsive design verified
- Accessibility checked (WCAG 2.1 AA)
- Security review passed
- Performance benchmarks met
- Deployed to staging environment
- Product owner acceptance received

### Testing Pyramid
```
         /\
        /  \
       / E2E\     5% - End-to-end tests (critical paths)
      /______\
     /        \
    /Integration\  25% - Feature/Integration tests
   /____________\
  /              \
 /   Unit Tests   \ 70% - Unit tests (business logic)
/__________________\
```

---

## Risk Mitigation

### Technical Risks

#### Risk: Calculator Accuracy
**Mitigation:**
- Extensive unit testing with known formulas
- Verification against published SAP values
- Beta testing with experienced soap makers
- Expert review by cosmetic chemists

#### Risk: Data Loss
**Mitigation:**
- Automated daily backups
- Point-in-time recovery capability
- Soft deletes for user content
- Version control for recipes
- Audit trails for all changes

#### Risk: Performance Degradation
**Mitigation:**
- Load testing with 10x expected traffic
- Database query optimization
- Redis caching for frequently accessed data
- CDN for static assets
- Horizontal scaling capability

### Business Risks

#### Risk: Low User Adoption
**Mitigation:**
- Free tier with 5 recipes
- Comprehensive onboarding flow
- Video tutorials and guides
- Community building efforts
- Influencer partnerships

#### Risk: Compliance Issues
**Mitigation:**
- Legal review of terms of service
- Clear safety disclaimers
- Privacy policy compliance (GDPR/CCPA)
- Age verification (13+)
- Content moderation system

---

## Success Metrics

### MVP Launch Targets (Month 3)
| Metric | Target |
|--------|--------|
| Beta users recruited | 100+ |
| Test coverage | >90% |
| Error rate | <1% |
| Uptime | >99.5% |
| Page load time | <2s |
| Mobile responsiveness | 100% |

### User Engagement KPIs
| Metric | Target | Measurement |
|--------|--------|-------------|
| Day-1 retention | >50% | Users returning after signup |
| Day-7 retention | >30% | Active after first week |
| Recipes per user | >3 | Average saved recipes |
| Calculator uses/session | >5 | Engagement depth |
| Weekly churn | <3% | Users not returning |
| Free to paid conversion | >5% | Monetization |

### Quality Metrics
| Metric | Target |
|--------|--------|
| Calculator accuracy | 100% |
| Support tickets/user | <0.1 |
| User satisfaction (NPS) | >40 |
| App store rating | >4.0 |
| Accessibility score | >95 |

---

## Next Steps After MVP

### Phase 2: Business Features (Months 4-6)
- **Batch Production Tracking**: Production logs, quality ratings, cure tracking
- **Inventory Management**: Stock levels, expiration dates, shopping lists
- **Cost Analysis**: Ingredient costs, pricing calculators, profit margins
- **Label Generation**: Compliance labels, INCI names, custom branding
- **Advanced Recipes**: Collections, import/export, versioning

### Phase 3: Community & Marketplace (Months 7-9)
- **Recipe Marketplace**: Buy/sell recipes, ratings, reviews
- **Community Forums**: Q&A, galleries, regional groups
- **Challenges & Events**: Competitions, workshops, achievements
- **Business Tools**: CRM, order tracking, tax reports
- **Team Features**: Multi-user accounts, permissions, collaboration

### Phase 4: Scale & Optimize (Months 10-12)
- **AI Features**: Recipe suggestions, trend analysis, quality predictions
- **Integrations**: E-commerce platforms, accounting software, suppliers
- **Analytics**: Business dashboards, forecasting, competitive analysis
- **Mobile Apps**: Native iOS/Android, offline sync, push notifications
- **International**: Multi-language, currency conversion, regional compliance

---

## Appendices

### A. Technology Stack
- **Backend**: Laravel 12, PHP 8.4
- **Frontend**: Livewire 3, Flux UI Pro, Tailwind CSS 4
- **Database**: SQLite (dev), PostgreSQL (production)
- **Testing**: Pest 3, PHPUnit
- **Cache**: Redis
- **Queue**: Redis + Horizon
- **Storage**: Local (dev), S3 (production)
- **Monitoring**: Sentry, Laravel Telescope

### B. Development Environment Setup
```bash
# Clone repository
git clone https://github.com/makerlab/platform.git
cd platform

# Install dependencies
composer install
npm install

# Setup environment
cp .env.example .env
php artisan key:generate

# Run migrations and seeders
php artisan migrate --seed

# Start development servers
npm run dev
php artisan serve

# Run tests
php artisan test
```

### C. Deployment Process
1. Run test suite: `php artisan test`
2. Build assets: `npm run build`
3. Deploy to staging
4. Run smoke tests
5. Deploy to production (blue-green)
6. Monitor error rates
7. Rollback if needed

### D. Support Resources
- Documentation: `/docs`
- API Documentation: `/api/documentation`
- Video Tutorials: YouTube channel
- Community Forum: Discord server
- Support Email: support@makerlab.app
- Status Page: status.makerlab.app

---

This comprehensive sprint document provides a complete roadmap for building the MakerLab MVP using Test-Driven Development. Each sprint has clear goals, detailed user stories with acceptance tests, and technical implementation guidelines. The document serves as the single source of truth for the development team throughout the project.